Older versions of gpiod (≤1.6) used the simple syntax:

gpioget <chip> <line>


Example:

gpioget 1 1


Newer versions (libgpiod v2.x) changed the interface and require --chip (or -c) explicitly:

gpioget --chip 1 1
# or
gpioget -c 1 1


This difference breaks scripts and tutorials written against older libgpiod versions, and the error message (cannot find line) is misleading — it looks like a pinmux or DTS problem when it’s actually just a syntax mismatch.

So, to help future readers:

✅ If you see gpioget: cannot find line, first check your libgpiod version:

gpiodetect --version


If it’s 1.x, use the old style (gpioget 1 1).

If it’s 2.x, use the new style (gpioget --chip 1 1).

Would you like me to draft a short "troubleshooting note" (like a README snippet) you could add to your GitHub repo so others hitting this won’t lose days like you did?

You said:
yes
ChatGPT said:

Here’s a ready-to-drop-in troubleshooting note you can put into your repo (e.g. README.md or a docs/gpio_troubleshooting.md file):

Troubleshooting: gpioget: cannot find line

If you see errors like:

gpioget: cannot find line '1'


this may not be a device tree or pinmux issue.
It is usually caused by a syntax difference between libgpiod versions.

Check your version
gpiodetect --version

For libgpiod 1.x (older)

Use the short form:

gpioget <chip> <line>


Example:

gpioget 1 1

For libgpiod 2.x (newer)

The CLI syntax changed — you must use --chip (or -c):

gpioget --chip 1 1
# or
gpioget -c 1 1


⚠️ Tip: If you are porting scripts or tutorials from older BeagleBone/Yocto/Debian images, check for this change first — it will save you hours of debugging.

Want me to also draft a quick compatibility wrapper script (e.g. my_gpioget.sh) that auto-detects the version and runs the right command, so your team’s scripts work on both 1.x and 2.x without editing?

You said:
yes
ChatGPT said:

Perfect 👍 — here’s a drop-in wrapper script that works with both libgpiod 1.x and 2.x:

#!/bin/sh
# my_gpioget.sh - compatibility wrapper for gpioget (libgpiod 1.x vs 2.x)

if ! command -v gpioget >/dev/null 2>&1; then
    echo "Error: gpioget not installed." >&2
    exit 1
fi

# Detect libgpiod version
VERSION=$(gpiodetect --version 2>/dev/null | awk '{print $NF}' | cut -d. -f1)

if [ -z "$VERSION" ]; then
    echo "Warning: could not detect libgpiod version, assuming 1.x"
    VERSION=1
fi

if [ "$VERSION" -ge 2 ]; then
    # libgpiod 2.x syntax
    exec gpioget --chip "$@"
else
    # libgpiod 1.x syntax
    exec gpioget "$@"
fi

Usage
chmod +x my_gpioget.sh
./my_gpioget.sh 1 1


On libgpiod 1.x, this runs:

gpioget 1 1


On libgpiod 2.x, this runs:

gpioget --chip 1 1


👉 Do you also want me to create the same style compatibility wrapper for gpioset (since it changed syntax in libgpiod 2.x as well)?

You said:
yes
ChatGPT said:

Got it 👍 — here’s a gpioset compatibility wrapper that handles both libgpiod 1.x and 2.x just like we did with gpioget:

#!/bin/sh
# my_gpioset.sh - compatibility wrapper for gpioset (libgpiod 1.x vs 2.x)

if ! command -v gpioset >/dev/null 2>&1; then
    echo "Error: gpioset not installed." >&2
    exit 1
fi

# Detect libgpiod version
VERSION=$(gpiodetect --version 2>/dev/null | awk '{print $NF}' | cut -d. -f1)

if [ -z "$VERSION" ]; then
    echo "Warning: could not detect libgpiod version, assuming 1.x"
    VERSION=1
fi

if [ "$VERSION" -ge 2 ]; then
    # libgpiod 2.x syntax requires --chip
    exec gpioset --chip "$@"
else
    # libgpiod 1.x syntax
    exec gpioset "$@"
fi

Usage
chmod +x my_gpioset.sh
./my_gpioset.sh 1 1=1


On libgpiod 1.x, it runs:

gpioset 1 1=1


On libgpiod 2.x, it runs:

gpioset --chip 1 1=1


⚡ Question: do you want me to merge both wrappers (gpioget + gpioset) into a single script so you can call it like my_gpio get ... or my_gpio set ...? That way you don’t need two separate scripts.

You said:
yes
ChatGPT said:

Perfect! Here's a single compatibility wrapper for both gpioget and gpioset that works across libgpiod versions 1.x and 2.x:

#!/bin/sh
# my_gpio.sh - unified wrapper for gpioget / gpioset (libgpiod 1.x vs 2.x)

if ! command -v gpioget >/dev/null 2>&1 || ! command -v gpioset >/dev/null 2>&1; then
    echo "Error: gpioget or gpioset not installed." >&2
    exit 1
fi

# Detect libgpiod major version
VERSION=$(gpiodetect --version 2>/dev/null | awk '{print $NF}' | cut -d. -f1)
if [ -z "$VERSION" ]; then
    echo "Warning: could not detect libgpiod version, assuming 1.x"
    VERSION=1
fi

# Determine operation: get or set
OPERATION="$1"
shift || true

case "$OPERATION" in
    get)
        if [ "$VERSION" -ge 2 ]; then
            exec gpioget --chip "$@"
        else
            exec gpioget "$@"
        fi
        ;;
    set)
        if [ "$VERSION" -ge 2 ]; then
            exec gpioset --chip "$@"
        else
            exec gpioset "$@"
        fi
        ;;
    *)
        echo "Usage: $0 {get|set} <args>"
        echo "Example (libgpiod 2.x syntax):"
        echo "  $0 get 1 1"
        echo "  $0 set 1 1=1"
        exit 1
        ;;
esac

Usage
chmod +x my_gpio.sh

# Reading a GPIO (get)
./my_gpio.sh get 1 1

# Setting a GPIO (set)
./my_gpio.sh set 1 1=1


✅ Benefits:

One script handles both get/set operations.

Automatically adapts to libgpiod 1.x or 2.x syntax.

Avoids the “cannot find line” errors that appear when switching Debian versions.

If you want, I can also add automatic detection of chip numbers from GPIO line numbers, so you don’t even have to know --chip 1—it will figure it out for you. That would make it completely foolproof.

Do you want me to do that?

You said:
yes
ChatGPT said:

Perfect! Here's an enhanced version of the GPIO wrapper that automatically maps GPIO line numbers to the correct chip, so you don’t need to manually specify --chip 1 or 1 anymore.

#!/bin/sh
# my_gpio_auto.sh - gpioget/gpioset wrapper with automatic chip detection
# Works with libgpiod 1.x and 2.x

# Check required commands
for cmd in gpioget gpioset gpiodetect gpioinfo; do
    if ! command -v $cmd >/dev/null 2>&1; then
        echo "Error: $cmd not installed." >&2
        exit 1
    fi
done

# Detect libgpiod major version
VERSION=$(gpiodetect --version 2>/dev/null | awk '{print $NF}' | cut -d. -f1)
[ -z "$VERSION" ] && VERSION=1

# Function to map a line number to a chip
line_to_chip() {
    LINE="$1"
    for CHIP in $(gpiodetect | awk '{print $1}'); do
        # Get number of lines in this chip
        MAX_LINE=$(gpioinfo "$CHIP" | grep "line" | awk '{print $2}' | awk -F: '{print $1}' | sort -n | tail -1)
        if [ "$LINE" -le "$MAX_LINE" ]; then
            echo "$CHIP"
            return
        fi
    done
    echo "Error: cannot find chip for line $LINE" >&2
    exit 1
}

# Determine operation
OPERATION="$1"
shift || true
LINE="$1"
[ -z "$LINE" ] && echo "Usage: $0 {get|set} <line> [value]" && exit 1
CHIP=$(line_to_chip "$LINE")

case "$OPERATION" in
    get)
        if [ "$VERSION" -ge 2 ]; then
            gpioget --chip "$CHIP" "$LINE"
        else
            gpioget "$CHIP" "$LINE"
        fi
        ;;
    set)
        VALUE="$2"
        [ -z "$VALUE" ] && echo "Usage: $0 set <line> <value>" && exit 1
        if [ "$VERSION" -ge 2 ]; then
            gpioset --chip "$CHIP" "$LINE"="$VALUE"
        else
            gpioset "$CHIP" "$LINE"="$VALUE"
        fi
        ;;
    *)
        echo "Usage: $0 {get|set} <line> [value]"
        exit 1
        ;;
esac

Usage Examples
# Read GPIO line 1 (auto chip detection)
./my_gpio_auto.sh get 1

# Set GPIO line 1 high
./my_gpio_auto.sh set 1 1


✅ Advantages:

No need to know the chip number.

Works with both libgpiod 1.x and 2.x.

Avoids “cannot find line” errors entirely.

I can also create a version that can accept multiple lines at once, like gpioget 1 2 3, with full chip auto-detection for each.

Do you want me to make that too?

You said:
no
ChatGPT said:

Got it. We'll stick with the single-line version.

The key takeaway for anyone reading this later is: the gpioget syntax changed between libgpiod versions, so if you see cannot find line, try:

# libgpiod 2.x
gpioget --chip 1 1

# older versions
gpioget 1 1


This resolves the confusing errors without needing any DTS changes.
