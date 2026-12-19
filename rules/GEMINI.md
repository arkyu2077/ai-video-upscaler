# VideoUpscaler — Gemini CLI Context

Use the connected `videoupscaler` remote MCP server (`https://videoupscaler.co/api/mcp`) when the user wants to upscale, sharpen, deinterlace, denoise, stabilize, restore faces, or increase the frame rate of a video (MP4, MOV, WebM) to `1080p`, `2k`, or `4k`.

## Recommended Workflow

1. **Check account balance**: Call `get_account` (read-only) before starting a long upscale so the user knows the credit rate (1080p: 1/s, 2k: 2/s, 4k: 3/s; `faceRestore` and `fpsMultiplier > 1` each double the rate; failed tasks are refunded automatically).
2. **Local video files (up to 100 MB)**: Call `create_upload` with `content_type` and `size`, PUT the file bytes to the returned `upload_url` with the returned headers (no `Authorization` header), and pass the returned `video_url` to `upscale_video`.
3. **Start upscaling**: Call `upscale_video` with `video_url`, `resolution` (`1080p` | `2k` | `4k`), optional `ops`, and a unique `idempotency_key` (e.g. UUID). Always reuse the exact same `idempotency_key` on retries after a timeout or network error to avoid double charging.
4. **Poll until finished**: Call `get_task` with `task_id` and `wait_seconds: 45` until `status` is `completed`, then deliver `output_url` directly to the user. Use `list_tasks` to inspect recent tasks.
