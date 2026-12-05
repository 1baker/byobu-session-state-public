# Byobu Session State — Snapshot Planner

Preview what a Byobu/tmux snapshot describes before deciding whether to restore it. This standalone Python tool reads snapshot files as data. It does not source them, execute recorded commands, or restore a session.

From the repository root with Python 3.10 or later, try the included fictional snapshot:

```sh
python3 bin/byobu-session-plan restore \
  --snapshot-root examples --snapshot-name demo \
  --restart-processes 0 --restart-codex 0
```

In plain English: this prints the demo session, its window and the pane path without contacting tmux. For your own snapshots, point the command at your local snapshot directory. Keep snapshots and output private: real ones may contain paths and session identifiers.

The planner can also inspect autosave and unreferenced snapshot state without applying a change. Run `python3 bin/byobu-session-plan --help` for the available commands. The optional `restore --check-target` checks whether the named session exists on your local tmux server.

This export includes only the planner and a synthetic example. It excludes the restore runner, agent launchers, services, and private snapshots. See [LICENSE](LICENSE) for the MIT terms and copyright notices.
