# harness-setup

## Installation

Copy the files into your agent harness's global locations:

- `AGENTS.md` → the harness's global instructions file
- `skills` → the harness's global skills directory
- `agents` → the harness's global agents directory

Back up any existing files you overwrite, verify the copies match the originals, then restart the harness or start a new session.

If the harness has no matching location for a part (for example, it has no `agents` directory or no skill mechanism), look for a similar structure the harness does support. Decide whether that part's content can be converted to fit it, then ask the user for permission before making any conversion.
