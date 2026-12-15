# GA4 interaction events

Analytics starts on page load by default (2026-12-15). A saved opt-out is respected on all pages. Local previews do not send GA traffic.

| Event | Trigger / parameters |
| --- | --- |
| fact_open | Article dialog opened; fact_id, category, content_type |
| random_fact | Random short fact; fact_id, content_type |
| fact_bookmark | Bookmark toggled; fact_id, content_type, saved |
| share | Clipboard write succeeded; method=copy, content_id, content_type |
| category_select | Topic selected; category |
| species_filter | Species selected; species |
| knowledge_search | Nonempty search settles for 700ms; result_count only |
| section_navigate | In-page navigation link clicked; section |
| species_view | At least half a species card enters viewport after opt-in, once per page; species |
| reference_click | Article or species reference clicked; link_url |
| quiz_start | First answer in a quiz attempt |
| quiz_answer | Answer submitted; question_id, correct |
| quiz_complete | Results shown; score, total |
| quiz_restart | Restart clicked |

`content_type` is short_fact or long_story. Search text is never transmitted. This is website instrumentation; GA custom dimensions and key-event settings have not been configured in the Analytics account.
