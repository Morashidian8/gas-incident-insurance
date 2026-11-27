# Instructions for AI coding assistants

Read `HANDOVER.md` (full project handover: domain rules, intentional decisions, history, deploy, gaps) and then `docs/AI-HANDOFF.md` completely before making any change. It explains the architecture, file map, build/test commands and the rules (business rules duplicated in js/workflow.js and wordpress/.../includes/workflow.php, Persian RTL UI, visual system in docs/VISUAL.md).

Always run `npm test` and `php wordpress/tests/workflow-test.php` after changes, and build with tools/build_single.py then tools/build_wp.py.
