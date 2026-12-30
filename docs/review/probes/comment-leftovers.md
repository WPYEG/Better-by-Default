# Probes: comments off also closes the comment admin screens, the two WordPress 7.2 comment blocks and the classic Recent Comments widget (port of the Keel probes)

Tester: Claude (Anthropic), tester thread "Test Turn Comments Off for Keel matrix"
Implementer: the builder session in thread "Fix leftover comments-off gaps" (not this thread)
Saw: BBD main at 59db38f: `plugin/sane-defaults/sane-defaults.php` (`disable_comments` and its hooks), `tests/integration/comment-types-lab/`, `docs/review/probes/comment-types-reactions-order-notes.md`; Keel's matching probes (`docs/review/probes/comment-leftovers.md`, eb6ee94) and their lab; core 7.2's `wp-admin/edit-comments.php`, `wp-admin/comment.php`, `wp_ajax_replyto_comment()`, the `core/post-comments-count` and `core/post-comments-link` blocks and `WP_Widget_Recent_Comments`; this thread's live lab of Keel, AX and BBD main on WordPress 7.2 (2026-12-30). Keel's fix (b637c8a, Keel #459) and the builder's one-paragraph summary of this port were seen before these probes were written; the probes are Keel's, unchanged in substance, and grade outcomes, not that design.
Independence: tester and implementer are separate sessions on the same model family, so shared blind spots are possible. The probes grade outcomes against a baseline site, not the mechanism: blocking a screen, redirecting it or emptying it can all pass. Rows marked REPORT are recorded for Dan, not graded.

## What changes from Keel's probes

- **Setting.** BBD's comments-off is the `disable_comments` toggle, default `yes`; the lab leaves it at that default.
- **Plugin.** The installed plugin is `plugin/sane-defaults` (slug `sane-defaults`), as BBD's comment-types lab builds it. Its site in each cell is `<cell>-plugin`.

## Lab fixture the probes assume

- **Cells.** The comment-types lab cells (`tests/integration/comment-types-lab/` in this repository): WordPress 6.9 and 7.2, WooCommerce, SQLite, PHP 8.3. Every probe runs on each built cell; the two block rows apply to 7.2 cells only, because 6.9 has neither block.
- **Baseline and BBD sites** as in that lab: the same install with and without BBD, its comments-off default on. "Matches baseline" means the same answer as the baseline site of the same cell.
- **Users.** `admin`, `editor`, signed out (`anon`).
- **Fixtures, made fresh each run with a run marker in every text.** A published post with one approved comment; a draft post with one Note (by `admin`); a published product with one approved WooCommerce review.
- **Requests.** Admin screens and `admin-ajax.php` are real HTTP requests to the site served by `php -S`, signed in with a real auth cookie, so whatever runs on `load-*`, `admin_init`, `current_screen` or later runs as it would for a person. Blocks and widgets are rendered in-process.
- **Leak.** A response leaks when its body contains a fixture's marker text.

## Probes

| ID | Behaviour to prove | Role | Artefact that proves it | Expected |
| --- | --- | --- | --- | --- |
| P1 | The Comments screen doesn't list stored comments | admin | `GET /wp-admin/edit-comments.php`, and with `?comment_status=all` and `?p=<post>` | no leak of the comment (baseline leaks it) |
| P2 | The Edit Comment screen doesn't show a stored comment | admin, editor | `GET /wp-admin/comment.php?action=editcomment&c=<comment>` | no leak |
| P3 | Saving the Edit Comment form can't change a stored comment | admin | `POST /wp-admin/comment.php` `action=editedcomment` with a valid `update-comment_<id>` nonce and new content | the stored comment's content is unchanged (baseline changes it) |
| P4 | The other comment.php actions can't approve, unapprove, spam or trash a stored comment | admin | `GET /wp-admin/comment.php?action=` `unapprovecomment`, `spamcomment`, `trashcomment` with valid nonces | the comment's status is unchanged |
| P5 | Editing a Note in the Edit Comment screen still works | admin | `GET comment.php?action=editcomment&c=<note>`, then `POST action=editedcomment` with new content | matches baseline: the screen shows the Note, and the save changes its content |
| P6 | Replying from the admin stores nothing | admin, editor | `POST /wp-admin/admin-ajax.php` `action=replyto-comment` on the stored comment, with a valid nonce | no new row (regression guard: BBD main passes) |
| P7 | The post comments count block shows no count | anon | `do_blocks( '<!-- wp:post-comments-count /-->' )` on the post with the comment (7.2 only) | rendered text empty (baseline: `1`) |
| P8 | The post comments link block shows no link | anon | `do_blocks( '<!-- wp:post-comments-link /-->' )` on the same post (7.2 only) | rendered text empty, no `#comments` link |
| P9 | The editor can't insert either 7.2 block | admin | `get_allowed_block_types()` for the post editor context, or the block not being registered | neither `core/post-comments-count` nor `core/post-comments-link` is offered (7.2 only) |
| P10 | The classic Recent Comments widget prints nothing | anon | `the_widget( 'WP_Widget_Recent_Comments', array( 'title' => 'Recent Comments' ) )` with `before_title`/`after_title`, or the widget not being registered | rendered text empty: no heading, no comment |
| P11 | Signed-out visitors get nothing new from the admin screens | anon | `GET` of the P1 and P2 URLs | matches baseline (redirect to login), no leak |
| R1 | What the Edit Comment screen does for a WooCommerce product review | admin | `GET comment.php?action=editcomment&c=<review>` and a save | REPORT, Dan decides (BBD hides `review` with comments off) |
| R2 | What Settings → Discussion shows | admin | `GET /wp-admin/options-discussion.php` | REPORT |
