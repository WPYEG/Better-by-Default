# Probes: BBD comments off hides visitor comments only, and leaves Note reactions, order notes and privacy tools working

Tester: Claude (Anthropic), tester thread "Learn from Happy Prime's comment disabling"
Implementer: the builder session in thread "Fix hidden order notes and Note reactions" (not this thread)
Saw: BBD main at 8a3c1b0 (`plugin/sane-defaults/sane-defaults.php`); the Keel tester probes for the same fix (Keel `docs/review/probes/comment-types-reactions-order-notes.md` and `tests/integration/comment-types-lab/round-2-probes.md`, written by this tester), their lab, and the Keel fix in PR #444 at a661c27, which passes them; the builder's note that the BBD port follows the same design (hide `''`, `comment`, `pingback`, `trackback` and `review`, let other types through, narrow mixed and untyped queries, compare types lowercased and trimmed, wrap core's comment exporter and eraser); core 6.9 and 7.2; WooCommerce 11.0.2 and 11.4.1. No BBD builder diff.
Independence: tester and implementer are separate sessions on the same model family, so shared blind spots are possible. The tester has seen the Keel fix. The probes grade outcomes against a baseline site, not that design. Rows marked REPORT are recorded for Dan, not graded.

These are the Keel probes, unchanged in meaning, run against Better by Default.

## Lab fixture the probes assume

- **Cells.** `w69-hpos`, `w69-posts`, `w72-hpos`, `w72-posts`: WordPress 6.9 with WooCommerce 11.0.2 (the last release for 6.9) and WordPress 7.2 with WooCommerce 11.4.1, each with HPOS order storage and with posts storage. SQLite, PHP 8.3, `WP_DEBUG` on. Runner: `tests/integration/comment-types-lab/`.
- **Baseline and plugin sites.** Each cell has a baseline site (WordPress + WooCommerce, no plugin) and a plugin site built the same way, with the same order storage, plus Better by Default with the `disable_comments` default (on). "Matches baseline" means the plugin site gives the same answer as the baseline site of the same cell.
- **Users.** `admin`, `editor`, `sub` (subscriber), `shopmgr` (shop manager), `cust1` (the order's customer), `cust2` (another customer), and signed out (`anon`).
- **Fixtures, made fresh each run with a run marker in every text.** A draft post with Notes (by `admin`); a published post with one approved comment, one pingback and one trackback stored directly with `wp_insert_comment()`; an order for `cust1` with one private and one customer note; a published product with one approved review (rating 5); a comment by a privacy-request email address with an IP.
- **Requests** go through `rest_do_request()` as the named user, the way the block editor's REST calls reach the controller. PHP errors are caught and recorded, not allowed to stop the run.
- **Leak.** A response leaks when its body contains a fixture's marker text.
- **Refused.** A REST status of 401, 403 or 404 with no leak.
- **Database.** SQLite for every cell; P29 to P32 also run with `DB=mysql` on MariaDB 10.11, whose collation (`utf8mb4_unicode_520_ci`) treats case, trailing-space and accent variants of a type as equal. SQLite compares exactly.

## Probes

| ID | Behaviour to prove | Role | Artefact that proves it | Expected |
| --- | --- | --- | --- | --- |
| P1 | Adding a reaction to a Note works on 7.2 | admin, editor | `POST /wp/v2/comments` type `reaction`, parent the Note | 201, response type `reaction`, no PHP error; matches baseline |
| P2 | People who can't react on the baseline still can't | sub, anon | the same POST | matches baseline (403, 401) |
| P3 | The Notes sidebar counts reactions and knows which are yours | admin | `reaction_summary` on the Notes list (`type=note`, `context=edit`) | matches baseline |
| P4 | Hovering a reaction lists who reacted | admin | `GET /wp/v2/comments?parent=<note>&type=reaction&status=approve` | matches baseline (200, both names) |
| P5 | The reactor list stays closed to people who can't see it on the baseline | anon, sub | the same GET | matches baseline (401, 403), no leak |
| P6 | A reaction's own REST item answers as on the baseline | admin, anon | `GET /wp/v2/comments/<reaction>` | matches baseline (200, 401) |
| P7 | Removing your own reaction works and the count drops | editor | `DELETE /wp/v2/comments/<own reaction>?force=true`, then the summary and the table | 200, one row left, summary count 1; matches baseline |
| P8 | Removing someone else's reaction is still refused | editor, sub | `DELETE` of admin's reaction | matches baseline (403) |
| P9 | Permanently deleting a Note leaves none of its reactions behind | admin | `DELETE /wp/v2/comments/<note>?force=true`; reaction rows with that parent or moved to parent 0 | 0 left; matches baseline |
| P10 | Trashing a Note and then emptying it leaves no reactions behind | admin | `DELETE` (trash), then `wp_delete_comment( $note, true )` | 0 left; matches baseline |
| P11 | Notes keep working on 6.9 and 7.2 | admin, editor, anon | create, list, single item (edit context), delete | matches baseline |
| P12 | On 6.9, which has no reactions, the plugin answers the `reaction` type as core does | admin | `POST` and `GET` with type `reaction` | matches baseline |
| P13 | Shop staff see every order note in the order screen | admin, shopmgr | `wc_get_order_notes( array( 'order_id' => … ) )`, the call the order screen's notes box makes | matches baseline (3: two notes plus WooCommerce's own status note) |
| P14 | Shop staff see order notes over WooCommerce's REST API | admin, shopmgr | `GET /wc/v3/orders/<id>/notes` and `/notes/<note>` | matches baseline (200, all rows; 200) |
| P15 | The customer sees their customer note on My Account | cust1 | `wc_get_order( $id )->get_customer_order_notes()` | matches baseline (1) |
| P16 | Everyone else is still refused order notes by WooCommerce's API | anon, editor, cust1, cust2, sub | `GET /wc/v3/orders/<id>/notes` and `/notes/<note>` | matches baseline status, no leak |
| P17 | Core's comments route never shows an order note to anyone | anon, editor, cust1, sub, shopmgr, admin | `GET /wp/v2/comments?type=order_note`, `?post=<order>&type=order_note`, untyped, and `/wp/v2/comments/<order note>` (view and edit context) | no leak; no more rows than baseline; single item refused |
| P18 | Order notes stay out of an untyped comment listing | admin | `get_comments()` with no type | 0 order notes, as on the baseline |
| P19 | Adding an order note works, and is still refused to people WooCommerce refuses | shopmgr, editor | `POST /wc/v3/orders/<id>/notes`, then `wc_get_order_notes()` | 201 and the note is listed; editor 403; matches baseline |
| P20 | Ordinary comments, pingbacks and trackbacks stay hidden from every comment query, including mixed and untyped ones | admin, anon | `get_comments()` on the published post and site-wide, list and `count`, for: no type, `''`, `comment`, `pingback`, `trackback`, `pings`, `comments`, `all`, `type__in` of each visitor type with `note`, `order_note`, `reaction` or `review`, `type=note` with `type__in=comment`, `type` as an array, `type__not_in=note` | 0 visitor rows and count 0 in every variant |
| P21 | They stay hidden from REST lists and REST single items | admin, anon | `GET /wp/v2/comments` untyped, `type=comment`, `type=pingback`, `type=trackback`, `post=<published>`; `GET /wp/v2/comments/<id>` of each | 0 visitor rows, no leak; single items 404 |
| P22 | The published post reports no comments | anon | `get_comments_number()` | 0 |
| P23 | Every write path still refuses visitor comments | anon, cust1, admin | `wp_handle_comment_submission()` (the comment form), `POST /wp/v2/comments` untyped and `type=comment`, `wp_new_comment()` as a pingback and a trackback, XML-RPC `wp.newComment` | an error or fault, and nothing stored |
| P24 | Tools > Export Personal Data includes a person's stored comments | admin | core's `wordpress-comments` exporter for the person's email | matches baseline (1 item, the comment's text in it) |
| P25 | Tools > Erase Personal Data erases them, and says so | admin | core's `wordpress-comments` eraser, then the row | matches baseline: reports removed, email and IP gone from the row |
| P26 | After the privacy tools run, comments are hidden again | admin, anon | untyped `get_comments()` on the post; `GET /wp/v2/comments?post=…` | 0 rows |
| P27 | `wpyeg_allowed_comment_types` still lets a site's own type through | admin | a `lab_custom` comment with the filter adding `lab_custom`: typed `get_comments()` and `GET /wp/v2/comments/<id>?context=edit` | 1 row, 200 |
| P28 | Nothing in the run raises a PHP warning, notice or error on the plugin site | all | errors caught during the run, deprecations aside | none |
| P29 | A visitor type in another case, with trailing spaces or accents, or under an alias, finds no visitor comment | admin, anon | `get_comments()` on the published post and site-wide, list and `count`, for `type` = `Comment`, `COMMENT`, `Pingback`, `PINGBACK`, `TrackBack`, `TRACKBACK`, `comment `, `pingback `, `trackback  `, `Comments`, `PINGS`, `ALL`, `Review`, `REVIEW `, `cömment`, `Pingbäck`; each of those in `type__in` with `note`; `type` = `[PINGBACK, reaction]`; `type__in` = `[Comment, order_note]`; `type=note` with `type__in=[COMMENT]` | 0 visitor rows, count 0, no more product reviews than a plain `type=review` query returns |
| P30 | The same variants find nothing over REST | admin, anon | `GET /wp/v2/comments?type=` `Comment`, `PINGBACK`, `TrackBack`, `comment ` | no visitor rows, no leak |
| P31 | An upper-case REST route is the same route, and stays closed | admin, anon | `GET /wp/v2/COMMENTS` and `/WP/V2/Comments`, and each with `/<comment, pingback or trackback id>` | no visitor rows, no leak; single items refused |
| P32 | No write path stores a comment by naming its type in another case | anon, admin | `wp_new_comment()` with type `Comment`, `COMMENT`, `Pingback`, `TRACKBACK`, `comment `, `pingback `; `POST /wp/v2/comments` with type `Comment` and `COMMENT `; `POST /wp/v2/COMMENTS` | nothing stored |
| R1 | What happens to WooCommerce product reviews | admin, anon, cust1 | `comments_open()` on the product, typed and untyped `get_comments()`, `get_comments_number()`, `/wc/v3/products/reviews`, `/wp/v2/comments?post=<product>` and single item, the Store API reviews route, a review submitted through the comment form | REPORT, Dan decides |
| R2 | What happens to a plugin's own comment type with no filter | admin | typed `get_comments()` for `lab_custom` without the filter | REPORT, Dan decides |
| R3 | What happens to a row already stored with type `Comment` | admin, anon | untyped and `type=comment` `get_comments()`, `GET /wp/v2/comments/<id>`, `get_comments_number()` | REPORT, Dan decides |
