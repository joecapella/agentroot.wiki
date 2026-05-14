# Tools and Approval Flow

AgentRoot includes safe tool execution so your local model can edit
files and automate work without risk.

---

## Why approvals exist

Certain actions are destructive (write file, run command). These always
require a manual approval. The UI shows a diff preview and an
Approve/Reject button.

---

## Tool Categories

### Safe tools (no approval)

- read_file
- list_directory
- grep
- find_files
- git_status
- git_diff
- fetch_url

### Destructive tools (approval required)

- write_file
- search_replace
- run_command

---

## Example: File edit flow

1. You ask: "Refactor the chat hook to use a smaller model"
2. The model calls read_file to inspect the code
3. The model calls write_file with new content
4. AgentRoot shows a diff and asks you to approve
5. Once approved, the change is applied

---

## Tool Output

All tool calls are logged in the "Agent actions" panel inside the chat
thread.

- Success shows a green check
- Failures show a red error
- Approvals show a pause icon

---

## Security guarantees

- All file paths are sandboxed to the repo root
- Path traversal is rejected
- A rollback snapshot is created for destructive writes
- Undo is available when a diff is recorded
