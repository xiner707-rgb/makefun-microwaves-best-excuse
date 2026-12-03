# Microwave's Excuse

A one-line make.fun entry written in the voice of a microwave oven defending
itself: the plate spun beautifully for the entire cycle, so why is anyone
blaming it for the food still being cold? Rotation was performed flawlessly.
Heating, it insists, was somebody else's department.

## Running

```sh
python3 main.py
```

The program writes exactly one line (no trailing newline) to `entry.txt`
inside the directory named by the `MAKEFUN_OUTPUT_DIR` environment variable,
defaulting to `/output`. It creates that directory if needed. The output is
deterministic, UTF-8 encoded, and requires no network access.

Example with a custom output directory:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```
