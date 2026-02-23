 (cd "$(git rev-parse --show-toplevel)" && git apply --3way <<'EOF' 
diff --git a/work_helper.sh b/work_helper.sh
new file mode 100755
index 0000000000000000000000000000000000000000..fa80e3a938f81e55e8df9cd3fcdbc51e4dae93eb
--- /dev/null
+++ b/work_helper.sh
@@ -0,0 +1,85 @@
+#!/usr/bin/env bash
+set -euo pipefail
+
+NOTES_DIR="${HOME}/work-notes"
+TODAY_FILE="${NOTES_DIR}/$(date +%F).md"
+
+usage() {
+  cat <<'USAGE'
+Work Helper Script
+
+Usage:
+  ./work_helper.sh note "your note"
+  ./work_helper.sh tasks
+  ./work_helper.sh timer 25
+
+Commands:
+  note <text>   Add a timestamped note to today's markdown file.
+  tasks         Print unfinished markdown checkboxes from today's file.
+  timer <min>   Start a focus timer in minutes.
+USAGE
+}
+
+ensure_notes_dir() {
+  mkdir -p "${NOTES_DIR}"
+  if [[ ! -f "${TODAY_FILE}" ]]; then
+    {
+      echo "# Notes for $(date +%F)"
+      echo
+    } > "${TODAY_FILE}"
+  fi
+}
+
+add_note() {
+  local text="$1"
+  ensure_notes_dir
+  printf -- "- [%s] %s\n" "$(date +%H:%M)" "${text}" >> "${TODAY_FILE}"
+  echo "✅ Note saved to ${TODAY_FILE}"
+}
+
+show_tasks() {
+  ensure_notes_dir
+  echo "📌 Pending tasks for $(date +%F):"
+  rg '^\- \[ \]' "${TODAY_FILE}" || echo "No pending tasks found."
+}
+
+focus_timer() {
+  local minutes="$1"
+  if ! [[ "${minutes}" =~ ^[0-9]+$ ]] || [[ "${minutes}" -le 0 ]]; then
+    echo "Please provide a positive number of minutes."
+    exit 1
+  fi
+
+  local seconds=$((minutes * 60))
+  echo "⏳ Focus timer started for ${minutes} minute(s)..."
+  while [[ ${seconds} -gt 0 ]]; do
+    printf '\rRemaining: %02d:%02d' "$((seconds / 60))" "$((seconds % 60))"
+    sleep 1
+    seconds=$((seconds - 1))
+  done
+  printf '\n✅ Time is up! Take a short break.\n'
+}
+
+main() {
+  local cmd="${1:-}"
+  case "${cmd}" in
+    note)
+      shift
+      [[ $# -gt 0 ]] || { echo "Missing note text."; usage; exit 1; }
+      add_note "$*"
+      ;;
+    tasks)
+      show_tasks
+      ;;
+    timer)
+      shift
+      [[ $# -eq 1 ]] || { echo "Missing timer duration."; usage; exit 1; }
+      focus_timer "$1"
+      ;;
+    *)
+      usage
+      ;;
+  esac
+}
+
+main "$@"
 
EOF
)
