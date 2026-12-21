# Upstream review: v1.33.0

Previous upstream reference: `58fea3d33581871a2dbf94344261bea918ec6c65`
Incoming stable release: [`v1.33.0`](https://github.com/zed-industries/zed/releases/tag/v1.33.0) (`3b41dc26161f439597e42a189131869c46775d8c`)
[Upstream comparison](https://github.com/zed-industries/zed/compare/58fea3d33581871a2dbf94344261bea918ec6c65...3b41dc26161f439597e42a189131869c46775d8c)

**Manual approval required for this exact candidate, including a clean merge.**

A clean merge only means Git found no textual conflicts. It can introduce new workflows, defaults, startup hooks or other behavior. Every path below needs review; passing checks or an empty keyword scan never grants approval.

Fork baseline for the actual changes: `fae804031162360135bccf43bdbc20be7e22b5ee`.

**Behavior preservation: unverified.** 0 actual changed paths require review; 0 incoming automation paths were withheld. A maintainer must explicitly accept or remove the changes before approving.

## Merge state

The merge was aborted. This draft PR contains only this report; no upstream source has been integrated.

Conflicting paths:

- `.cargo/bundle-config.toml`
- `.github/workflows/after_release.yml`
- `.github/workflows/autofix_pr.yml`
- `.github/workflows/community_pr_board.yml`
- `.github/workflows/community_pr_board_refresh.yml`
- `.github/workflows/community_pr_cleanup.yml`
- `.github/workflows/deploy_collab.yml`
- `.github/workflows/pr_issue_labeler.yml`
- `.github/workflows/release.yml`
- `.github/workflows/release_nightly.yml`
- `.github/workflows/run_bundling.yml`
- `.github/workflows/run_tests.yml`
- `.github/workflows/slack_notify_community_automation_failure.yml`
- `.github/workflows/triage_queue_board.yml`
- `.github/workflows/wezel.yml`
- `AGENTS.md`
- `Cargo.lock`
- `Cargo.toml`
- `assets/keymaps/default-linux.json`
- `assets/keymaps/default-macos.json`
- `assets/settings/default.json`
- `crates/acp_thread/src/acp_thread.rs`
- `crates/acp_thread/src/connection.rs`
- `crates/acp_thread/src/terminal.rs`
- `crates/agent/Cargo.toml`
- `crates/agent/src/agent.rs`
- `crates/agent/src/db.rs`
- `crates/agent/src/sandboxing.rs`
- `crates/agent/src/templates/system_prompt.hbs`
- `crates/agent/src/tests/mod.rs`
- `crates/agent/src/thread.rs`
- `crates/agent/src/tools/grep_tool.rs`
- `crates/agent/src/tools/terminal_tool.rs`
- `crates/agent_servers/src/acp/auth_status.rs`
- `crates/agent_servers/src/acp/v1.rs`
- `crates/agent_servers/src/acp/v2.rs`
- `crates/agent_ui/src/agent_ui.rs`
- `crates/agent_ui/src/config_options.rs`
- `crates/agent_ui/src/conversation_view.rs`
- `crates/agent_ui/src/conversation_view/subagent_card.rs`
- `crates/agent_ui/src/conversation_view/thread_view.rs`
- `crates/agent_ui/src/message_editor.rs`
- `crates/agent_ui/src/profile_selector.rs`
- `crates/agent_ui/src/ui/agent_notification.rs`
- `crates/agent_ui_benchmarks/Cargo.toml`
- `crates/anthropic/src/completion.rs`
- `crates/audio/src/audio_pipeline.rs`
- `crates/auto_update_ui/Cargo.toml`
- `crates/auto_update_ui/src/auto_update_ui.rs`
- `crates/bedrock/Cargo.toml`
- `crates/bedrock/src/bedrock.rs`
- `crates/bedrock/src/models.rs`
- `crates/bench_metrics/Cargo.toml`
- `crates/client/src/telemetry.rs`
- `crates/client/src/user.rs`
- `crates/collab/src/db/queries/projects.rs`
- `crates/collab/tests/integration/git_tests.rs`
- `crates/copilot/src/copilot.rs`
- `crates/dap/src/transport.rs`
- `crates/dap_adapters/src/javascript.rs`
- `crates/dev_container/src/lib.rs`
- `crates/editor/src/code_completion_tests.rs`
- `crates/editor/src/code_context_menus.rs`
- `crates/editor/src/completions.rs`
- `crates/editor/src/editor.rs`
- `crates/editor/src/editor_tests.rs`
- `crates/editor/src/element.rs`
- `crates/editor/src/element/header.rs`
- `crates/editor/src/fold.rs`
- `crates/editor/src/git.rs`
- `crates/editor/src/inlays/inlay_hints.rs`
- `crates/editor/src/items.rs`
- `crates/extension_cli/src/main.rs`
- `crates/extension_host/src/wasm_host/wit/since_v0_8_0.rs`
- `crates/file_finder/src/file_finder.rs`
- `crates/file_finder/src/file_finder_tests.rs`
- `crates/fs/src/fake_git_repo.rs`
- `crates/fs/src/fs_watcher.rs`
- `crates/git/src/repository.rs`
- `crates/git_ui/src/branch_picker.rs`
- `crates/git_ui/src/git_graph.rs`
- `crates/git_ui/src/git_panel.rs`
- `crates/git_ui/src/git_panel/branch_mode.rs`
- `crates/git_ui/src/git_ui.rs`
- `crates/git_ui_core/src/worktree_picker.rs`
- `crates/google_ai/src/completion.rs`
- `crates/google_ai/src/google_ai.rs`
- `crates/gpui/Cargo.toml`
- `crates/gpui/build.rs`
- `crates/gpui/examples/README.md`
- `crates/gpui/examples/image/image.rs`
- `crates/gpui/examples/image_gallery.rs`
- `crates/gpui/examples/input.rs`
- `crates/gpui/examples/painting.rs`
- `crates/gpui/examples/paths_bench.rs`
- `crates/gpui/examples/system_notifications.rs`
- `crates/gpui/examples/testing.rs`
- `crates/gpui/examples/view_example/example_editor.rs`
- `crates/gpui/examples/window_positioning.rs`
- `crates/gpui/src/action.rs`
- `crates/gpui/src/app.rs`
- `crates/gpui/src/app/async_context.rs`
- `crates/gpui/src/app/bench_context.rs`
- `crates/gpui/src/app/context.rs`
- `crates/gpui/src/app/entity_map.rs`
- `crates/gpui/src/app/headless_app_context.rs`
- `crates/gpui/src/app/test_app.rs`
- `crates/gpui/src/app/test_context.rs`
- `crates/gpui/src/app/visual_test_context.rs`
- `crates/gpui/src/bounds_tree.rs`
- `crates/gpui/src/colors.rs`
- `crates/gpui/src/element.rs`
- `crates/gpui/src/elements/anchored.rs`
- `crates/gpui/src/elements/animation.rs`
- `crates/gpui/src/elements/canvas.rs`
- `crates/gpui/src/elements/container_query.rs`
- `crates/gpui/src/elements/deferred.rs`
- `crates/gpui/src/elements/div.rs`
- `crates/gpui/src/elements/image_cache.rs`
- `crates/gpui/src/elements/img.rs`
- `crates/gpui/src/elements/list.rs`
- `crates/gpui/src/elements/surface.rs`
- `crates/gpui/src/elements/svg.rs`
- `crates/gpui/src/elements/text.rs`
- `crates/gpui/src/elements/uniform_list.rs`
- `crates/gpui/src/executor.rs`
- `crates/gpui/src/geometry.rs`
- `crates/gpui/src/gestures.rs`
- `crates/gpui/src/gpui.rs`
- `crates/gpui/src/input.rs`
- `crates/gpui/src/interactive.rs`
- `crates/gpui/src/key_dispatch.rs`
- `crates/gpui/src/keymap.rs`
- `crates/gpui/src/keymap/binding.rs`
- `crates/gpui/src/keymap/context.rs`
- `crates/gpui/src/path_builder.rs`
- `crates/gpui/src/platform.rs`
- `crates/gpui/src/platform/keystroke.rs`
- `crates/gpui/src/platform/test/display.rs`
- `crates/gpui/src/platform/test/platform.rs`
- `crates/gpui/src/platform/test/window.rs`
- `crates/gpui/src/platform/visual_test.rs`
- `crates/gpui/src/profiler.rs`
- `crates/gpui/src/profiler/hang.rs`
- `crates/gpui/src/profiler/hang/monitor.rs`
- `crates/gpui/src/profiler/journal.rs`
- `crates/gpui/src/queue.rs`
- `crates/gpui/src/randomized_element_tree.rs`
- `crates/gpui/src/scene.rs`
- `crates/gpui/src/style.rs`
- `crates/gpui/src/styled.rs`
- `crates/gpui/src/subscription.rs`
- `crates/gpui/src/svg_renderer.rs`
- `crates/gpui/src/tab_stop.rs`
- `crates/gpui/src/taffy.rs`
- `crates/gpui/src/text_system.rs`
- `crates/gpui/src/text_system/font_features.rs`
- `crates/gpui/src/text_system/line.rs`
- `crates/gpui/src/text_system/line_layout.rs`
- `crates/gpui/src/text_system/line_wrapper.rs`
- `crates/gpui/src/view.rs`
- `crates/gpui/src/window.rs`
- `crates/gpui_apple/Cargo.toml`
- `crates/gpui_apple/build.rs`
- `crates/gpui_apple/src/dispatcher.rs`
- `crates/gpui_apple/src/gpui_apple.rs`
- `crates/gpui_apple/src/metal_atlas.rs`
- `crates/gpui_apple/src/metal_renderer.rs`
- `crates/gpui_apple/src/open_type.rs`
- `crates/gpui_apple/src/shaders.metal`
- `crates/gpui_apple/src/text_system.rs`
- `crates/gpui_linux/Cargo.toml`
- `crates/gpui_linux/src/gpui_linux.rs`
- `crates/gpui_linux/src/linux.rs`
- `crates/gpui_linux/src/linux/dispatcher.rs`
- `crates/gpui_linux/src/linux/headless.rs`
- `crates/gpui_linux/src/linux/headless/window.rs`
- `crates/gpui_linux/src/linux/platform.rs`
- `crates/gpui_linux/src/linux/wayland/client.rs`
- `crates/gpui_linux/src/linux/wayland/clipboard.rs`
- `crates/gpui_linux/src/linux/wayland/display.rs`
- `crates/gpui_linux/src/linux/wayland/serial.rs`
- `crates/gpui_linux/src/linux/wayland/window.rs`
- `crates/gpui_linux/src/linux/x11.rs`
- `crates/gpui_linux/src/linux/x11/client.rs`
- `crates/gpui_linux/src/linux/x11/clipboard.rs`
- `crates/gpui_linux/src/linux/x11/display.rs`
- `crates/gpui_linux/src/linux/x11/window.rs`
- `crates/gpui_linux/src/linux/xdg_desktop_portal.rs`
- `crates/gpui_macos/Cargo.toml`
- `crates/gpui_macos/src/display.rs`
- `crates/gpui_macos/src/display_link.rs`
- `crates/gpui_macos/src/events.rs`
- `crates/gpui_macos/src/gpui_macos.rs`
- `crates/gpui_macos/src/keyboard.rs`
- `crates/gpui_macos/src/pasteboard.rs`
- `crates/gpui_macos/src/platform.rs`
- `crates/gpui_macos/src/system_notifications.rs`
- `crates/gpui_macos/src/window.rs`
- `crates/gpui_macos/src/window_appearance.rs`
- `crates/gpui_macros/Cargo.toml`
- `crates/gpui_macros/src/derive_inspector_reflection.rs`
- `crates/gpui_macros/src/property_test.rs`
- `crates/gpui_platform/Cargo.toml`
- `crates/gpui_platform/benches/inspector_render.rs`
- `crates/gpui_platform/benches/randomized_element_tree.rs`
- `crates/gpui_platform/src/gpui_platform.rs`
- `crates/gpui_shared_string/Cargo.toml`
- `crates/gpui_shared_string/gpui_shared_string.rs`
- `crates/gpui_util/src/lib.rs`
- `crates/gpui_web/Cargo.toml`
- `crates/gpui_web/examples/hello_web/Cargo.toml`
- `crates/gpui_web/examples/hello_web/index.html`
- `crates/gpui_web/examples/hello_web/test_canvas_fallback.mjs`
- `crates/gpui_web/examples/hello_web/test_queue.mjs`
- `crates/gpui_web/src/dispatcher.rs`
- `crates/gpui_web/src/display.rs`
- `crates/gpui_web/src/events.rs`
- `crates/gpui_web/src/http_client.rs`
- `crates/gpui_web/src/platform.rs`
- `crates/gpui_web/src/viewport.rs`
- `crates/gpui_web/src/window.rs`
- `crates/gpui_wgpu/Cargo.toml`
- `crates/gpui_wgpu/src/cosmic_text_system.rs`
- `crates/gpui_wgpu/src/shaders.wgsl`
- `crates/gpui_wgpu/src/shaders_storage.wgsl`
- `crates/gpui_wgpu/src/shaders_subpixel.wgsl`
- `crates/gpui_wgpu/src/shaders_webgl.wgsl`
- `crates/gpui_wgpu/src/wgpu_atlas.rs`
- `crates/gpui_wgpu/src/wgpu_context.rs`
- `crates/gpui_wgpu/src/wgpu_renderer.rs`
- `crates/gpui_windows/Cargo.toml`
- `crates/gpui_windows/build.rs`
- `crates/gpui_windows/src/clipboard.rs`
- `crates/gpui_windows/src/direct_manipulation.rs`
- `crates/gpui_windows/src/direct_write.rs`
- `crates/gpui_windows/src/directx_renderer.rs`
- `crates/gpui_windows/src/display.rs`
- `crates/gpui_windows/src/events.rs`
- `crates/gpui_windows/src/platform.rs`
- `crates/gpui_windows/src/shaders.hlsl`
- `crates/gpui_windows/src/vsync.rs`
- `crates/gpui_windows/src/window.rs`
- `crates/http_client/Cargo.toml`
- `crates/http_client/src/http_client.rs`
- `crates/image_viewer/src/image_viewer.rs`
- `crates/input_latency_ui/src/input_latency_ui.rs`
- `crates/keymap_editor/src/keymap_editor.rs`
- `crates/language/src/proto.rs`
- `crates/language/src/syntax_map/syntax_map_tests.rs`
- `crates/language_core/src/highlight_cache.rs`
- `crates/language_model/src/registry.rs`
- `crates/language_models/Cargo.toml`
- `crates/language_models/src/provider/bedrock.rs`
- `crates/language_models/src/provider/ollama.rs`
- `crates/language_models/src/provider/open_ai.rs`
- `crates/language_models/src/provider/opencode.rs`
- `crates/languages/Cargo.toml`
- `crates/languages/src/lib.rs`
- `crates/languages/src/python.rs`
- `crates/livekit_client/Cargo.toml`
- `crates/markdown/src/markdown.rs`
- `crates/markdown/src/mermaid.rs`
- `crates/mermaid_render/Cargo.toml`
- `crates/mermaid_render/src/mermaid_render.rs`
- `crates/mermaid_render/src/postprocess/accent_colors.rs`
- `crates/mermaid_render/src/postprocess/accent_colors/class_diagram.rs`
- `crates/mermaid_render/src/postprocess/accent_colors/mindmap.rs`
- `crates/mermaid_render/src/postprocess/inject_css.rs`
- `crates/mermaid_render/src/render.rs`
- `crates/mermaid_render/tests/check_invalid_attrs.rs`
- `crates/miniprofiler_ui/src/miniprofiler_ui.rs`
- `crates/multi_buffer/src/multi_buffer.rs`
- `crates/multi_buffer/src/multi_buffer_tests.rs`
- `crates/node_runtime/Cargo.toml`
- `crates/node_runtime/src/node_runtime.rs`
- `crates/notifications/Cargo.toml`
- `crates/onboarding/src/onboarding.rs`
- `crates/open_ai/src/completion.rs`
- `crates/open_ai/src/open_ai.rs`
- `crates/openai_subscribed/src/openai_subscribed.rs`
- `crates/path/src/rel_path.rs`
- `crates/project/src/agent_server_store.rs`
- `crates/project/src/git_store.rs`
- `crates/project/src/lsp_command.rs`
- `crates/project/src/lsp_store.rs`
- `crates/project/src/project.rs`
- `crates/project/src/project_search.rs`
- `crates/project/src/terminals.rs`
- `crates/project/src/trusted_worktrees.rs`
- `crates/project/tests/integration/project_tests.rs`
- `crates/project/tests/integration/search.rs`
- `crates/proto/proto/zed.proto`
- `crates/recent_projects/src/remote_connections.rs`
- `crates/refineable/derive_refineable/Cargo.toml`
- `crates/release_channel/src/lib.rs`
- `crates/remote/src/remote_client.rs`
- `crates/remote/src/transport/docker.rs`
- `crates/remote/src/transport/mock.rs`
- `crates/remote/src/transport/ssh.rs`
- `crates/remote/src/transport/wsl.rs`
- `crates/remote_server/Cargo.toml`
- `crates/remote_server/src/headless_project.rs`
- `crates/remote_server/src/main.rs`
- `crates/remote_server/src/remote_editing_tests.rs`
- `crates/remote_server/src/server.rs`
- `crates/remote_server/tests/command.rs`
- `crates/repl/src/components/kernel_options.rs`
- `crates/repl/src/notebook/notebook_ui.rs`
- `crates/sandbox/src/macos_seatbelt.rs`
- `crates/sandbox/src/sandbox.rs`
- `crates/sandbox/src/windows_psec.rs`
- `crates/sandbox_linux/Cargo.toml`
- `crates/sandbox_linux/DESIGN.md`
- `crates/sandbox_linux/examples/end_to_end.rs`
- `crates/sandbox_linux/src/broker.rs`
- `crates/sandbox_linux/src/dns.rs`
- `crates/sandbox_linux/src/helper.rs`
- `crates/sandbox_linux/src/net.rs`
- `crates/sandbox_linux/src/policy.rs`
- `crates/sandbox_linux/src/protocol.rs`
- `crates/sandbox_linux/src/sandbox_linux.rs`
- `crates/sandbox_linux/src/seccomp.rs`
- `crates/sandbox_linux/src/supervisor.rs`
- `crates/scheduler/Cargo.toml`
- `crates/scheduler/src/executor.rs`
- `crates/scheduler/src/scheduler.rs`
- `crates/scheduler/src/test_scheduler.rs`
- `crates/scheduler/src/tests.rs`
- `crates/settings/src/keymap_file.rs`
- `crates/settings/src/settings.rs`
- `crates/settings/src/settings_store.rs`
- `crates/settings_content/src/settings_content.rs`
- `crates/settings_ui/src/page_data.rs`
- `crates/settings_ui/src/pages.rs`
- `crates/settings_ui/src/pages/edit_prediction_provider_setup.rs`
- `crates/settings_ui/src/pages/external_agents_page.rs`
- `crates/settings_ui/src/pages/llm_providers_page.rs`
- `crates/settings_ui/src/pages/sandbox_settings.rs`
- `crates/settings_ui/src/pages/skill_creator.rs`
- `crates/settings_ui/src/pages/skills_setup.rs`
- `crates/settings_ui/src/settings_ui.rs`
- `crates/sidebar/src/sidebar.rs`
- `crates/sidebar/src/sidebar_tests.rs`
- `crates/sum_tree/Cargo.toml`
- `crates/sum_tree/src/sum_tree.rs`
- `crates/tab_switcher/src/tab_switcher.rs`
- `crates/tasks_ui/Cargo.toml`
- `crates/tasks_ui/src/tasks_ui.rs`
- `crates/terminal/src/terminal.rs`
- `crates/terminal_view/src/terminal_view.rs`
- `crates/title_bar/Cargo.toml`
- `crates/title_bar/src/title_bar.rs`
- `crates/ui/src/components/ai.rs`
- `crates/ui/src/components/context_menu.rs`
- `crates/ui/src/components/scrollbar.rs`
- `crates/util/Cargo.toml`
- `crates/util/src/shell.rs`
- `crates/vim/src/normal/search.rs`
- `crates/workspace/src/toast_layer.rs`
- `crates/workspace/src/workspace.rs`
- `crates/worktree/src/worktree.rs`
- `crates/zed/Cargo.toml`
- `crates/zed/src/main.rs`
- `crates/zed/src/visual_test_runner.rs`
- `crates/zed/src/watcher_debug.rs`
- `crates/zed/src/zed.rs`
- `crates/zed/src/zed/open_listener.rs`
- `crates/zed/src/zed/telemetry_log.rs`
- `crates/zed/src/zed/windows_only_instance.rs`
- `docs/AGENTS.md`
- `docs/src/account/plans-and-pricing.md`
- `docs/src/account/zed-hosted-models.md`
- `docs/src/ai/agent-settings.md`
- `docs/src/ai/use-a-gateway.md`
- `docs/src/languages/python.md`
- `docs/src/reference/all-settings.md`
- `script/github-community-pr-board.py`
- `tooling/xtask/Cargo.toml`
- `tooling/xtask/src/tasks/gpui.rs`
- `tooling/xtask/src/tasks/gpui/publish_plan.rs`
- `tooling/xtask/src/tasks/gpui/registry.rs`

## Incoming automation held out of the candidate

No automation was imported into the candidate. Review the incoming automation paths below even if the merge conflicted.

## Actual changes to Ned requiring approval

No application changes were integrated; approval is still required once a candidate is resolved.

## All incoming upstream changes and potential behavior impact

| Change | Path | Potential effect requiring review |
| --- | --- | --- |
| Deleted | `.agents/skills/gpui-bench/SKILL.md` | AI or collaboration surface; verify it stays unavailable |
| Modified | `.cargo/bundle-config.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `.config/typos.toml` | Other upstream change; effect on Ned needs manual review |
| Modified | `.github/actionlint.yml` | GitHub automation, permissions, checks or publication |
| Modified | `.github/workflows/autofix_pr.yml` | GitHub automation, permissions, checks or publication |
| Modified | `.github/workflows/pr_issue_labeler.yml` | GitHub automation, permissions, checks or publication |
| Added | `.github/workflows/publish_gpui.yml` | GitHub automation, permissions, checks or publication |
| Modified | `.github/workflows/run_tests.yml` | GitHub automation, permissions, checks or publication |
| Modified | `AGENTS.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `Cargo.lock` | Dependencies, compilation, packaging or release behavior |
| Modified | `Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `Dockerfile-cross.dockerignore` | Other upstream change; effect on Ned needs manual review |
| Modified | `assets/icons/file_icons/docker.svg` | Application assets, themes or branding |
| Modified | `assets/keymaps/default-macos.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/keymaps/linux/jetbrains.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/keymaps/macos/jetbrains.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/keymaps/specific-overrides-macos.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/keymaps/specific-overrides.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/settings/default.json` | Defaults, settings, shortcuts or feature availability |
| Deleted | `assets/themes/.gitkeep` | Application assets, themes or branding |
| Modified | `clippy.toml` | Other upstream change; effect on Ned needs manual review |
| Modified | `corgi.toml` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/acp_thread.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/connection.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/terminal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/agent/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/agent/src/agent.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/db.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/native_agent_server.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/sandboxing.rs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent/src/templates/create_file_prompt.hbs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent/src/templates/edit_file_prompt_diff_fenced.hbs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent/src/templates/edit_file_prompt_xml.hbs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent/src/templates/experimental_system_prompt.hbs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/templates/system_prompt.hbs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tests/mod.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/thread.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/thread_store.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tool_permissions.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/edit_session/streaming_fuzzy_matcher.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/evals/edit_file.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/evals/write_file.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/grep_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/terminal_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_servers/src/acp/auth_status.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_servers/src/acp/v1.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_servers/src/acp/v2.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_settings/src/agent_settings.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_skills/agent_skills.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/agent_ui/src/agent_diff.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/agent_panel.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/agent_ui.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/completion_provider.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/config_options.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/conversation_view.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/conversation_view/subagent_card.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/conversation_view/thread_search_bar.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/conversation_view/thread_view.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/external_source_prompt.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/inline_assistant.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/inline_prompt_editor.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/mention_set.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/message_editor.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/model_selector.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/model_selector_popover.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/profile_selector.rs` | AI or collaboration surface; verify it stays unavailable |
| Added | `crates/agent_ui/src/system_notifications.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/thread_metadata_store.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/thread_worktree_archive.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/ui.rs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent_ui/src/ui/agent_notification.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui_benchmarks/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/ai_onboarding/src/agent_api_keys_onboarding.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/ai_onboarding/src/agent_panel_onboarding_content.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/ai_onboarding/src/ai_onboarding.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ai_onboarding/src/plan_definitions.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/anthropic/src/anthropic.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/anthropic/src/completion.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/audio/src/audio_pipeline.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/auto_update/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/auto_update/src/auto_update.rs` | Privacy, networking, background work or updates |
| Modified | `crates/bedrock/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/bedrock/src/bedrock.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/bedrock/src/capability_catalog.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/bedrock/src/model_catalog.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/bedrock/src/models.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/bench_metrics/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/bench_metrics/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/bench_metrics/src/bench_metrics.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/buffer_diff/src/buffer_diff.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/call/src/call_impl/participant.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/call_hierarchy/src/call_hierarchy.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/cli/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/client/src/client.rs` | Privacy, networking, background work or updates |
| Modified | `crates/client/src/llm_token.rs` | Privacy, networking, background work or updates |
| Modified | `crates/client/src/user.rs` | Privacy, networking, background work or updates |
| Modified | `crates/cloud_api_types/src/plan.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/collab/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/collab/migrations.sqlite/20221109000000_test_schema.sql` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/migrations/20251208000000_test_schema.sql` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/collab/seed/github_users.json` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/ids.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/queries/buffers.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/queries/extensions.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/queries/notifications.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/queries/projects.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/queries/rooms.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/tables/channel_member.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/tables/extension.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/rpc.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/db_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/db_tests/db_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/editor_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/git_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/integration_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/remote_editing_collaboration_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/test_server.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab_ui/src/notifications/incoming_call_notification.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab_ui/src/notifications/project_shared_notification.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collections/src/collections.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/component_preview/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/component_preview/examples/component_preview.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/context_server/src/client.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/copilot/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/copilot/src/copilot.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/copilot/src/request.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/copilot_chat/src/model.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/copilot_ui/src/copilot_ui.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/copilot_ui/src/sign_in.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/dap/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/dap/src/adapters.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap/src/client.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap/src/transport.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap_adapters/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/dap_adapters/src/dap_adapters.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap_adapters/src/go.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap_adapters/src/javascript.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap_adapters/src/python.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/db/README.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/db/src/db.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/debugger_ui/src/debugger_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/debugger_ui/src/session/running.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/debugger_ui/src/tests/debugger_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/devcontainer_json.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/devcontainer_manifest.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/docker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/features.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/edit_prediction/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/edit_prediction/benches/ts_error_count.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction/src/edit_prediction.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction/src/license_detection.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/edit_prediction_cli/src/headless.rs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/edit_prediction_cli/src/lib.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/load_project.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/editor/src/actions.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/clangd_ext.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/clipboard.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/code_completion_tests.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/code_context_menus.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/completions.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/display_map.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/display_map/block_map.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/display_map/tab_map.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/editor.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/editor_tests.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/element.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/element/header.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/fold.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/git.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/git/blame.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/hover_links.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/inlays/inlay_hints.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/input.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/items.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/jsx_tag_auto_close.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/navigation.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/runnables.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/rust_analyzer_ext.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/split.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor_benchmarks/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/eval_cli/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/eval_cli/src/headless.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/eval_cli/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension/src/extension.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension/src/extension_host_proxy.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension/src/types.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/extension/src/types/slash_command.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension_cli/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension_host/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/extension_host/benches/extension_compilation_benchmark.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension_host/src/extension_host.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension_host/src/extension_store_test.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension_host/src/headless_host.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension_host/src/wasm_host.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension_host/src/wasm_host/wit.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension_host/src/wasm_host/wit/since_v0_8_0.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extensions_ui/src/extension_suggestions.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/file_finder/src/file_finder.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/file_finder/src/file_finder_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fs/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/fs/src/fake_git_repo.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fs/src/fs.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fs/src/fs_watcher.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fs/src/fs_watcher/diagnostics.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git/clippy.toml` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git/src/repository.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_hosting_providers/src/providers/gitlab.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/git_ui/src/branch_picker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/commit_context_menu.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/diff_multibuffer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/git_graph.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/git_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/git_panel/branch_mode.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/git_ui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/project_diff.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/solo_diff_view.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/staged_diff.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/unstaged_diff.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui_core/src/worktree_picker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/google_ai/src/completion.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/google_ai/src/google_ai.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/README.md` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/benches/focus_cleanup.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/build.rs` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui/docs/contexts.md` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/docs/key_dispatch.md` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/README.md` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/a11y.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/active_state_bug.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/anchor.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/animation.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/data_table.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/drag_drop.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/example_support/fonts.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/focus_visible.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/gif_viewer.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/gradient.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/grid_layout.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/hello_world.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/image/app-icon.png` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/image/arrow_circle.svg` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/image/black-cat-typing.gif` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/image/color.svg` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/image/exif-orientation-rotate-180.jpg` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/image/image.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/image_gallery.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/image_loading.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/input.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/layer_shell.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/list_example.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/mouse_pressure.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/move_entity_between_windows.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/native_view.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/native_view_appkit_field.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/on_window_close_quit.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/opacity.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/ownership_post.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/painting.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/paths_bench.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/pattern.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/popover.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/scrollable.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/set_menus.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/shadow.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/svg/dragon.svg` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/svg/svg.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/svg_animation.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/system_notifications.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/tab_stop.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/testing.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/text.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/text_layout.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/text_wrapper.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/toggle_headless.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/tree.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/uniform_list.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/view_example/example_editor.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/view_example/example_input.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/view_example/example_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/view_example/example_text_area.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/view_example/view_example_main.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/window_movable.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/window_positioning.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/window_shadow.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/resources/windows/gpui.manifest.xml` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/resources/windows/gpui.rc` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/_accessibility.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/_ownership_and_data_flow.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/action.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/app.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/app/async_context.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/app/bench_context.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/app/context.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/app/entity_map.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/app/headless_app_context.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/app/test_app.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/app/test_context.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/app/visual_test_context.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/arena.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/asset_cache.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/assets.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/bench.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/bounds_tree.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/color.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/colors.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/debug_overlay.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/element.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/anchored.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/animation.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/canvas.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/container_query.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/deferred.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/div.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/image_cache.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/img.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/list.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/mod.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/surface.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/svg.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/text.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/elements/uniform_list.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/executor.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/geometry.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/gestures.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/global.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/gpui.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/hot_reload.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/input.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/inspector.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/interactive.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/key_dispatch.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/keymap.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/keymap/binding.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/keymap/context.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/path_builder.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/path_winding.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/app_menu.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/keyboard.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/keystroke.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/layer_shell.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/platform_info.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/popup.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/scap_screen_capture.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/test.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/test/dispatcher.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/test/display.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/test/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/test/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/threaded_dispatcher.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform/visual_test.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/platform_scheduler.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/prelude.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/profiler.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/profiler/actions.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/profiler/hang.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/profiler/hang/monitor.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/profiler/journal.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/queue.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/randomized_element_tree.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/scene.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/seeds.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/shared_uri.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/spring.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/style.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/styled.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/subscription.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/svg_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/tab_stop.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/taffy.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/test.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/text_system.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/text_system/font_fallbacks.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/text_system/font_features.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/text_system/line.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/text_system/line_layout.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/text_system/line_wrapper.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/util.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/view.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/window/a11y.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/window/a11y/debug.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/window/native_view.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/window/prompts.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/tests/action_macros.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/tests/eq_hash.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_apple/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_apple/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_apple/build.rs` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_apple/src/dispatcher.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_apple/src/display_link.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_apple/src/gpui_apple.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_apple/src/keychain.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_apple/src/metal_atlas.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_apple/src/metal_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_apple/src/open_type.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_apple/src/process_info.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_apple/src/shaders.metal` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_apple/src/text_system.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_ios/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/examples/ios.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/examples/ios/app/Info.plist` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/examples/ios/build-simulator.sh` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/src/gpui_ios.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/src/ios.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/src/ios/application.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/src/ios/display.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/src/ios/events.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/src/ios/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/src/ios/text_input.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/src/ios/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_ios/tests/text_input.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_linux/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/gpui_linux.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/dispatcher.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/display_connection.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/headless.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/headless/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/keyboard.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/power.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/system_notifications.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/text_system.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/wayland.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/wayland/client.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/wayland/clipboard.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/wayland/cursor.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/wayland/display.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/wayland/layer_shell.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/wayland/popup.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/wayland/serial.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/wayland/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/x11.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/x11/client.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/x11/clipboard.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/x11/display.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/x11/event.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/x11/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/x11/xim_handler.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_linux/src/linux/xdg_desktop_portal.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_macos/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/display.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/display_link.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/events.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/gpui_macos.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/keyboard.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/pasteboard.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/screen_capture.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/system_notifications.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/window/native_views.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/window_appearance.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_macros/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/bench.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/derive_action.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/derive_app_context.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/derive_inspector_reflection.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/derive_into_element.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/derive_render.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/derive_visual_context.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/gpui_macros.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/property_test.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/register_action.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/styles.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/src/test.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/tests/derive_context.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/tests/derive_inspector_reflection.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macros/tests/render_test.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_platform/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_platform/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_platform/benches/atlas_upload.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_platform/benches/inspector_render.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_platform/benches/primitives.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_platform/benches/randomized_element_tree.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_platform/src/gpui_platform.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_shared_string/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_shared_string/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_shared_string/gpui_shared_string.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_util/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_util/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_util/src/arc_cow.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_util/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_web/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/.cargo/config.toml` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/.gitignore` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_web/examples/hello_web/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/dynamic_fonts.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/font_fallback_test.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/gallery.js` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/http_client_test.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/index.html` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/main.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/queue_test.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/rust-toolchain.toml` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/test_canvas_fallback.mjs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/test_http_client.mjs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/test_queue.mjs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/examples/hello_web/trunk.toml` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/canvas_fallback.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/canvas_text.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/dispatcher.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/display.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/events.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/glyph_cache.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/gpui_web.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/http_client.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/ime_mirror.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/keyboard.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/logging.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/run_replacements.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/text_system.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/viewport.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_web/src/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_wgpu/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_wgpu/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_wgpu/benches/layout_line.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_wgpu/src/cosmic_text_system.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_wgpu/src/gpui_wgpu.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_wgpu/src/shaders.wgsl` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_wgpu/src/shaders_storage.wgsl` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_wgpu/src/shaders_subpixel.wgsl` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_wgpu/src/shaders_webgl.wgsl` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_wgpu/src/wgpu_atlas.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_wgpu/src/wgpu_context.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_wgpu/src/wgpu_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_windows/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/build.rs` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui_windows/src/alpha_correction.hlsl` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/clipboard.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/destination_list.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/dialog.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/direct_manipulation.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/direct_write.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/directx_atlas.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/directx_devices.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/directx_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/dispatcher.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/display.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/events.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/gpui_windows.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/keyboard.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/shaders.hlsl` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/system_notifications.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/system_settings.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/util.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/vsync.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_windows/src/wrapper.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/grammars/src/python/injections.scm` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/grammars/src/rust/runnables.scm` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/http_client/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/http_client/LICENSE-APACHE` | Privacy, networking, background work or updates |
| Deleted | `crates/http_client/src/async_body.rs` | Privacy, networking, background work or updates |
| Deleted | `crates/http_client/src/http_client.rs` | Privacy, networking, background work or updates |
| Modified | `crates/image_viewer/src/image_viewer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/input_latency_ui/src/input_latency_ui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/inspector_ui/src/inspector.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/json_schema_store/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/json_schema_store/src/json_schema_store.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/keymap_editor/src/ui_components/keystroke_input.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/language/src/buffer.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/buffer_tests.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/language.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/language_registry.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/proto.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/syntax_map.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/syntax_map/syntax_map_tests.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language_core/src/grammar.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language_core/src/highlight_cache.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language_core/src/language_core.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language_core/src/queries.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language_model/src/language_model.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_model/src/registry.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_model_core/src/request.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_model_selector/src/language_model_selector.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/language_models/src/extension.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/language_models.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/bedrock.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/cloud.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/mistral.rs` | AI or collaboration surface; verify it stays unavailable |
| Added | `crates/language_models/src/provider/model_catalog_cache.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/ollama.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/open_ai.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/opencode.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models_cloud/src/language_models_cloud.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/languages/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/languages/src/bash.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/c.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/css.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/eslint.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/go.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/json.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/lib.rs` | Editing, files, LSP, completion or search behavior |
| Added | `crates/languages/src/npm.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/python.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/rust.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/tailwind.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/tailwindcss.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/typescript.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/vtsls.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/yaml.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/livekit_client/examples/test_app.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/livekit_client/src/livekit_client/playback.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/lsp/src/lsp.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/managed_resources/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Added | `crates/managed_resources/LICENSE-GPL` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/managed_resources/src/commands.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/managed_resources/src/managed_resources.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/markdown/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/markdown/examples/markdown.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/markdown/examples/markdown_as_child.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/markdown/src/html/html_rendering.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/markdown/src/markdown.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/markdown/src/mermaid.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/markdown_preview/src/markdown_preview_view.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/mermaid_render/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/mermaid_render/src/mermaid_render.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/mermaid_render/src/postprocess.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/mermaid_render/src/postprocess/accent_colors.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/mermaid_render/src/postprocess/accent_colors/class_diagram.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/mermaid_render/src/postprocess/accent_colors/mindmap.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/mermaid_render/src/postprocess/accent_colors/sequence_diagram.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/mermaid_render/src/postprocess/element_fixup.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/mermaid_render/src/postprocess/inject_css.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/mermaid_render/src/postprocess/strip_foreignobject.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/mermaid_render/src/postprocess/util.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/mermaid_render/src/render.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/mermaid_render/tests/check_invalid_attrs.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/mermaid_render/tests/gallery.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/miniprofiler_ui/src/miniprofiler_ui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/multi_buffer/src/multi_buffer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/multi_buffer/src/multi_buffer_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/node_runtime/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/node_runtime/src/node_runtime.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/node_runtime/src/system_node_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/node_runtime/tests/system_node.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/notifications/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/notifications/src/status_toast.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ollama/src/ollama.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/onboarding/src/onboarding.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/open_ai/src/completion.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/open_ai/src/open_ai.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/open_ai/src/responses.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/openai_subscribed/src/openai_subscribed.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/outline/src/outline.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/outline_panel/src/outline_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/path/src/rel_path.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/paths/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/paths/src/paths.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/platform_title_bar/src/platforms/platform_windows.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/prettier/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/prettier/src/prettier.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/project/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/project/src/agent_server_store.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/project/src/buffer_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/debugger/breakpoint_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/debugger/dap_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/debugger/session.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/git_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/git_store/diff_buffer_list.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/lsp_command.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/lsp_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/manifest_tree.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/prettier_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/project.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/project_search.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/project_settings.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/search.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/terminals.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/trusted_worktrees.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/worktree_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/tests/integration/project_tests.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/tests/integration/search.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/tests/integration/trusted_worktrees.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project_benchmarks/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/project_benchmarks/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/project_panel/src/project_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/project_panel/src/project_panel_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/project_panel/src/tests/undo.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/prompt_store/src/prompt_store.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/prompt_store/src/rules_to_skills_migration.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/proto/proto/git.proto` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/proto/proto/zed.proto` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/proto/src/proto.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/recent_projects/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/recent_projects/src/remote_connections.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/recent_projects/src/remote_servers.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/refineable/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/refineable/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/refineable/derive_refineable/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/refineable/derive_refineable/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/refineable/derive_refineable/src/derive_refineable.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/refineable/src/refineable.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/release_channel/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/remote/src/remote_client.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote/src/transport/docker.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote/src/transport/mock.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote/src/transport/ssh.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/remote_server/src/headless_project.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/src/main.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/src/remote_editing_tests.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/src/server.rs` | Privacy, networking, background work or updates |
| Added | `crates/remote_server/src/tcp.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/tests/command.rs` | Privacy, networking, background work or updates |
| Modified | `crates/repl/src/components/kernel_options.rs` | Notebook data, execution, kernels or completion |
| Modified | `crates/repl/src/notebook/cell.rs` | Notebook data, execution, kernels or completion |
| Modified | `crates/rope/benches/rope_benchmark.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/rope/src/rope.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/rpc/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/rpc/src/auth.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/src/macos_seatbelt.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/src/sandbox.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/src/windows_psec.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/sandbox_linux/DESIGN.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/examples/end_to_end.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/broker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/dns.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/helper.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/net.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/policy.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/sandbox_linux/src/policy/negated_suffix_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/protocol.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/sandbox_linux.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/seccomp.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/sandbox_linux/src/seccomp/tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/supervisor.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/scheduler/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/scheduler/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/scheduler/src/clock.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/scheduler/src/executor.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/scheduler/src/scheduler.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/scheduler/src/test_scheduler.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/scheduler/src/tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/search/src/buffer_search.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/search/src/buffer_search/registrar.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/search/src/project_search.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/settings/src/settings.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings/src/settings_store.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings/src/vscode_import.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_content/src/agent.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_content/src/fallible_options.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_content/src/language_model.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_content/src/settings_content.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_json/src/settings_json.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_profile_selector/src/settings_profile_selector.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/components/number_field.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/page_data.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/pages/audio_test_window.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/pages/llm_providers_page.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/settings_ui.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/shell_command_parser/src/shell_command_parser.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sidebar/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/sidebar/src/sidebar.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sidebar/src/sidebar_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sidebar/src/thread_switcher.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sqlez/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/sqlez/src/migrations.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sqlez/src/statement.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/sum_tree/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/sum_tree/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/sum_tree/src/cursor.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/sum_tree/src/property_test.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/sum_tree/src/sum_tree.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/sum_tree/src/tree_map.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/tab_switcher/src/tab_switcher.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/tab_switcher/src/tab_switcher_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/task/src/vscode_debug_format.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/tasks_ui/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/tasks_ui/src/tasks_ui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal/src/alacritty.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal/src/terminal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal_view/src/terminal_element.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal_view/src/terminal_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal_view/src/terminal_view.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/text/src/locator.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/text/src/text.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/theme_selector/src/icon_theme_selector.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/theme_selector/src/theme_selector.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/time_format/src/time_format.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/title_bar/src/plan_chip.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/ui/src/components/button/button_like.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/button/copy_button.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/button/icon_button.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/button/split_button.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/button/toggle_button.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/context_menu.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/scrollbar.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/util/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/util/src/shell.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/util/src/util.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/vim/src/normal/paste.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/normal/search.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/normal/yank.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/vim.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/visual.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_builtin_marks.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_change_sentence_object.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_delete_paragraph.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_delete_sentence_object.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_digraph_insert_multicursor.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_dot_repeat_registers.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_increment_zero_leading_zeros.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_marks.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_paragraph_object_with_landing_positions_not_at_beginning_of_line.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_period_mark.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_space_only_ascii_eol.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_visual_sentence_object.json` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/workspace/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/workspace/src/dock.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/item.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/multi_workspace.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/notifications.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/pane.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/persistence/model.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/toast_layer.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/workspace.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/worktree/src/worktree.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/worktree/tests/integration/worktree_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/zed/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/zed/RELEASE_CHANNEL` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/build.rs` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/zed/resources/windows/zed.iss` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/main.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/visual_test_runner.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/watcher_debug.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/zed.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/zed/quick_action_bar.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/zed/visual_tests.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/zed/windows_only_instance.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed_actions/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/AGENTS.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/account/billing.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/account/plans-and-pricing.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/account/zed-hosted-models.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/ai/agent-panel.md` | AI or collaboration surface; verify it stays unavailable |
| Modified | `docs/src/ai/agent-profiles.md` | AI or collaboration surface; verify it stays unavailable |
| Modified | `docs/src/ai/agent-settings.md` | AI or collaboration surface; verify it stays unavailable |
| Modified | `docs/src/ai/external-agents.md` | AI or collaboration surface; verify it stays unavailable |
| Modified | `docs/src/ai/privacy-and-security.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/ai/terminal-threads.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/ai/use-a-gateway.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/authentication.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/dev-containers.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/development.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/languages/java.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/languages/python.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/project-panel.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/reference/all-settings.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/terminal.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `extensions/glsl/extension.toml` | Other upstream change; effect on Ned needs manual review |
| Modified | `nix/build.nix` | Other upstream change; effect on Ned needs manual review |
| Modified | `script/bootstrap` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/bootstrap.ps1` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/bundle-windows.ps1` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/check-todos` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/danger/dangerfile.ts` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/exit-ci-if-dev-drive-is-full.ps1` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/github-community-pr-board.py` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/gpui-bench-compare` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/lib/blob-store.ps1` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/lib/squawk.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/licenses/zed-licenses.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/new-crate` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/reset_db` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/seed-db` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/setup-dev-driver.ps1` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/squawk` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/upload-nightly.ps1` | Dependencies, compilation, packaging or release behavior |
| Deleted | `tooling/corgi/patches/scratch/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `tooling/corgi/patches/scratch/LICENSE-APACHE` | Other upstream change; effect on Ned needs manual review |
| Deleted | `tooling/corgi/patches/scratch/build.rs` | Dependencies, compilation, packaging or release behavior |
| Deleted | `tooling/corgi/patches/scratch/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `tooling/xtask/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/crate_graph.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `tooling/xtask/src/tasks/gpui/forks.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `tooling/xtask/src/tasks/gpui/manifest.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/publish_plan.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/registry.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `tooling/xtask/src/tasks/gpui/release.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/validation.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/validation/apache_licensed.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/validation/unique_publish_names.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `tooling/xtask/src/tasks/web_examples.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows/autofix_pr.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `tooling/xtask/src/tasks/workflows/publish_gpui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows/run_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows/runners.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows/steps.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows/vars.rs` | Other upstream change; effect on Ned needs manual review |

## AI, telemetry, startup and background-task candidates

- `.github/workflows/publish_gpui.yml`
- `Cargo.lock`
- `Cargo.toml`
- `assets/settings/default.json`
- `crates/acp_thread/src/acp_thread.rs`
- `crates/acp_thread/src/connection.rs`
- `crates/agent/Cargo.toml`
- `crates/agent/src/agent.rs`
- `crates/agent/src/tests/mod.rs`
- `crates/agent/src/thread.rs`
- `crates/agent/src/tool_permissions.rs`
- `crates/agent/src/tools/terminal_tool.rs`
- `crates/agent_servers/src/acp/v1.rs`
- `crates/agent_servers/src/acp/v2.rs`
- `crates/agent_settings/src/agent_settings.rs`
- `crates/agent_ui/src/agent_panel.rs`
- `crates/agent_ui/src/agent_ui.rs`
- `crates/agent_ui/src/conversation_view.rs`
- `crates/agent_ui/src/conversation_view/subagent_card.rs`
- `crates/agent_ui/src/conversation_view/thread_view.rs`
- `crates/agent_ui/src/model_selector.rs`
- `crates/agent_ui/src/profile_selector.rs`
- `crates/agent_ui/src/thread_metadata_store.rs`
- `crates/ai_onboarding/src/agent_api_keys_onboarding.rs`
- `crates/ai_onboarding/src/agent_panel_onboarding_content.rs`
- `crates/anthropic/src/anthropic.rs`
- `crates/anthropic/src/completion.rs`
- `crates/audio/src/audio_pipeline.rs`
- `crates/bedrock/src/capability_catalog.rs`
- `crates/bedrock/src/models.rs`
- `crates/call_hierarchy/src/call_hierarchy.rs`
- `crates/client/src/llm_token.rs`
- `crates/collab/src/db/queries/rooms.rs`
- `crates/collab/tests/integration/db_tests/db_tests.rs`
- `crates/collab/tests/integration/remote_editing_collaboration_tests.rs`
- `crates/collab_ui/src/notifications/project_shared_notification.rs`
- `crates/context_server/src/client.rs`
- `crates/copilot/src/copilot.rs`
- `crates/copilot_ui/src/sign_in.rs`
- `crates/dap/src/transport.rs`
- `crates/dev_container/src/devcontainer_manifest.rs`
- `crates/dev_container/src/lib.rs`
- `crates/editor/src/code_context_menus.rs`
- `crates/editor/src/completions.rs`
- `crates/editor/src/editor_tests.rs`
- `crates/editor/src/element.rs`
- `crates/editor/src/element/header.rs`
- `crates/editor/src/inlays/inlay_hints.rs`
- `crates/editor/src/runnables.rs`
- `crates/editor_benchmarks/src/main.rs`
- `crates/extension_host/src/wasm_host.rs`
- `crates/extension_host/src/wasm_host/wit/since_v0_8_0.rs`
- `crates/file_finder/src/file_finder_tests.rs`
- `crates/fs/src/fs.rs`
- `crates/git/src/repository.rs`
- `crates/git_hosting_providers/src/providers/gitlab.rs`
- `crates/git_ui/Cargo.toml`
- `crates/git_ui/src/git_graph.rs`
- `crates/git_ui/src/git_panel.rs`
- `crates/git_ui/src/solo_diff_view.rs`
- `crates/git_ui_core/src/worktree_picker.rs`
- `crates/image_viewer/src/image_viewer.rs`
- `crates/language/src/buffer.rs`
- `crates/language/src/language.rs`
- `crates/language/src/language_registry.rs`
- `crates/language/src/syntax_map/syntax_map_tests.rs`
- `crates/language_model_core/src/request.rs`
- `crates/language_models/src/provider/bedrock.rs`
- `crates/language_models/src/provider/cloud.rs`
- `crates/language_models/src/provider/model_catalog_cache.rs`
- `crates/language_models/src/provider/opencode.rs`
- `crates/languages/Cargo.toml`
- `crates/languages/src/c.rs`
- `crates/languages/src/go.rs`
- `crates/languages/src/json.rs`
- `crates/languages/src/npm.rs`
- `crates/languages/src/python.rs`
- `crates/languages/src/rust.rs`
- `crates/languages/src/vtsls.rs`
- `crates/livekit_client/examples/test_app.rs`
- `crates/managed_resources/src/managed_resources.rs`
- `crates/markdown/src/html/html_rendering.rs`
- `crates/markdown/src/markdown.rs`
- `crates/markdown/src/mermaid.rs`
- `crates/markdown_preview/src/markdown_preview_view.rs`
- `crates/mermaid_render/src/mermaid_render.rs`
- `crates/mermaid_render/src/render.rs`
- `crates/mermaid_render/tests/check_invalid_attrs.rs`
- `crates/mermaid_render/tests/gallery.md`
- `crates/miniprofiler_ui/src/miniprofiler_ui.rs`
- `crates/multi_buffer/src/multi_buffer_tests.rs`
- `crates/node_runtime/Cargo.toml`
- `crates/node_runtime/src/node_runtime.rs`
- `crates/node_runtime/src/system_node_tests.rs`
- `crates/open_ai/src/completion.rs`
- `crates/open_ai/src/responses.rs`
- `crates/openai_subscribed/src/openai_subscribed.rs`
- `crates/outline_panel/src/outline_panel.rs`
- `crates/project/src/agent_server_store.rs`
- `crates/project/src/debugger/session.rs`
- `crates/project/src/git_store.rs`
- `crates/project/src/lsp_store.rs`
- `crates/project/src/trusted_worktrees.rs`
- `crates/project/tests/integration/project_tests.rs`
- `crates/project_benchmarks/src/main.rs`
- `crates/prompt_store/src/rules_to_skills_migration.rs`
- `crates/remote/src/transport/docker.rs`
- `crates/remote_server/src/headless_project.rs`
- `crates/remote_server/src/remote_editing_tests.rs`
- `crates/remote_server/src/server.rs`
- `crates/remote_server/src/tcp.rs`
- `crates/remote_server/tests/command.rs`
- `crates/sandbox/src/macos_seatbelt.rs`
- `crates/sandbox/src/sandbox.rs`
- `crates/sandbox_linux/examples/end_to_end.rs`
- `crates/sandbox_linux/src/dns.rs`
- `crates/sandbox_linux/src/helper.rs`
- `crates/search/src/buffer_search.rs`
- `crates/settings_content/src/agent.rs`
- `crates/settings_content/src/language_model.rs`
- `crates/settings_ui/src/page_data.rs`
- `crates/settings_ui/src/pages/audio_test_window.rs`
- `crates/settings_ui/src/settings_ui.rs`
- `crates/sidebar/src/sidebar.rs`
- `crates/sidebar/src/sidebar_tests.rs`
- `crates/terminal_view/src/terminal_view.rs`
- `crates/ui/src/components/button/button_like.rs`
- `crates/ui/src/components/button/copy_button.rs`
- `crates/ui/src/components/button/icon_button.rs`
- `crates/ui/src/components/scrollbar.rs`
- `crates/vim/src/normal/paste.rs`
- `crates/vim/src/visual.rs`
- `crates/workspace/src/multi_workspace.rs`
- `crates/workspace/src/notifications.rs`
- `crates/workspace/src/workspace.rs`
- `crates/worktree/tests/integration/worktree_tests.rs`
- `crates/zed/build.rs`
- `crates/zed/src/main.rs`
- `crates/zed/src/visual_test_runner.rs`
- `crates/zed/src/watcher_debug.rs`
- `crates/zed/src/zed.rs`
- `crates/zed/src/zed/windows_only_instance.rs`
- `crates/zed_actions/src/lib.rs`
- `docs/src/account/billing.md`
- `docs/src/account/plans-and-pricing.md`
- `docs/src/account/zed-hosted-models.md`
- `docs/src/ai/agent-panel.md`
- `docs/src/ai/agent-profiles.md`
- `docs/src/ai/agent-settings.md`
- `docs/src/ai/external-agents.md`
- `docs/src/ai/terminal-threads.md`
- `docs/src/ai/use-a-gateway.md`
- `docs/src/authentication.md`
- `docs/src/development.md`
- `docs/src/languages/java.md`
- `docs/src/languages/python.md`
- `docs/src/reference/all-settings.md`
- `extensions/glsl/extension.toml`
- `script/bundle-windows.ps1`
- `tooling/xtask/src/tasks/gpui/crate_graph.rs`
- `tooling/xtask/src/tasks/gpui/forks.rs`
- `tooling/xtask/src/tasks/gpui/manifest.rs`
- `tooling/xtask/src/tasks/gpui/publish_plan.rs`
- `tooling/xtask/src/tasks/workflows/publish_gpui.rs`

## Network-related additions

- `.github/workflows/publish_gpui.yml`
- `Cargo.lock`
- `Cargo.toml`
- `crates/agent/src/agent.rs`
- `crates/agent/src/tests/mod.rs`
- `crates/agent_servers/src/acp/v1.rs`
- `crates/anthropic/src/anthropic.rs`
- `crates/bedrock/src/capability_catalog.rs`
- `crates/dev_container/src/devcontainer_manifest.rs`
- `crates/dev_container/src/lib.rs`
- `crates/extension_host/src/wasm_host/wit/since_v0_8_0.rs`
- `crates/file_finder/src/file_finder_tests.rs`
- `crates/git_hosting_providers/src/providers/gitlab.rs`
- `crates/language_models/src/provider/bedrock.rs`
- `crates/language_models/src/provider/cloud.rs`
- `crates/language_models/src/provider/model_catalog_cache.rs`
- `crates/language_models/src/provider/opencode.rs`
- `crates/languages/Cargo.toml`
- `crates/languages/src/npm.rs`
- `crates/languages/src/vtsls.rs`
- `crates/markdown/src/markdown.rs`
- `crates/node_runtime/Cargo.toml`
- `crates/node_runtime/src/node_runtime.rs`
- `crates/node_runtime/src/system_node_tests.rs`
- `crates/open_ai/src/responses.rs`
- `crates/openai_subscribed/src/openai_subscribed.rs`
- `crates/project/src/agent_server_store.rs`
- `crates/project_benchmarks/src/main.rs`
- `crates/remote_server/src/remote_editing_tests.rs`
- `crates/remote_server/src/server.rs`
- `crates/remote_server/src/tcp.rs`
- `crates/sandbox/src/sandbox.rs`
- `crates/sandbox_linux/src/dns.rs`
- `crates/vim/src/normal/paste.rs`
- `crates/workspace/src/workspace.rs`
- `crates/zed/build.rs`
- `docs/src/account/billing.md`
- `docs/src/account/plans-and-pricing.md`
- `docs/src/account/zed-hosted-models.md`
- `docs/src/ai/use-a-gateway.md`
- `docs/src/authentication.md`
- `docs/src/development.md`
- `docs/src/languages/java.md`
- `docs/src/languages/python.md`
- `extensions/glsl/extension.toml`
- `script/bundle-windows.ps1`
- `tooling/xtask/src/tasks/gpui/crate_graph.rs`
- `tooling/xtask/src/tasks/gpui/forks.rs`
- `tooling/xtask/src/tasks/gpui/manifest.rs`
- `tooling/xtask/src/tasks/gpui/publish_plan.rs`
- `tooling/xtask/src/tasks/workflows/publish_gpui.rs`

## Required human review

- [ ] Review new startup hooks, background tasks, network endpoints, menus and command registrations.
- [ ] Confirm AI providers, agents and telemetry collectors remain disabled; review guard changes before refreshing hashes.
- [ ] Review Apple Silicon and Intel dependency audits, regression tests and development packages.
- [ ] Check Python kernel discovery and notebook open/save/data preservation.
- [ ] Review proxy-recorded startup traffic and benchmark artifacts; investigate unknown hosts or missing graphical checks.
- [ ] Confirm editor and remote-helper dependency trees still exclude call/audio, LiveKit and WebRTC implementations.
- [ ] Confirm signing remains manual and no upstream workflow can replace the fork with upstream binaries.
- [ ] Explicitly accept or remove every behavior change and document the decision in this PR; port any wanted upstream automation separately.
- [ ] After reviewing, manually run **Approve upstream candidate** on `main` with this PR number and its current full head SHA. Confirm the review checkbox. Approval expires on any new commit.
- [ ] Review the resulting Mac checks, then mark this draft ready and merge manually using a merge commit. No signed release is triggered by merging.
