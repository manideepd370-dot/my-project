# my-project

# Return batch result to the pipeline (must be the LAST cell)
import json
import notebookutils

total_files_loaded = sum(
    int(r["files_loaded"]) for r in summary_rows
) if summary_rows else 0

notebookutils.notebook.exit(json.dumps({
    "batch_id": str(BATCH_ID),
    "files_loaded": total_files_loaded
}))
