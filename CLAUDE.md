# FreeSWITCH Codebase Guide for AI Assistants

This document provides comprehensive guidance for AI assistants working with the FreeSWITCH codebase. It covers the repository structure, development workflows, coding conventions, and key patterns to follow when making changes.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Build System](#build-system)
4. [Module Architecture](#module-architecture)
5. [Coding Conventions](#coding-conventions)
6. [Development Workflow](#development-workflow)
7. [Testing](#testing)
8. [Common Tasks](#common-tasks)
9. [Key Files and Locations](#key-files-and-locations)
10. [Best Practices](#best-practices)

---

## Project Overview

**FreeSWITCH** is a Software Defined Telecom Stack that enables digital transformation from proprietary telecom switches to a versatile software implementation. It's a modular, cross-platform telecommunications platform written primarily in C.

- **Primary Language**: C (with scripting support for Lua, Python, Perl, Java, JavaScript, .NET)
- **License**: Mozilla Public License v1.1 (MPL)
- **Platform Support**: Linux, Windows, macOS, BSD, Solaris
- **Architecture**: Modular with ~182 loadable modules across 15 categories
- **Sponsor**: SignalWire (founded by original FreeSWITCH developers)

### Key Capabilities
- VoIP/SIP communications
- Conference calling
- IVR (Interactive Voice Response)
- Call routing and bridging
- Media processing (audio/video)
- Real-time communication protocols
- WebRTC support

---

## Repository Structure

### Top-Level Directory Organization

```
/home/user/freeswitch/
├── src/                    # Core source code and modules (PRIMARY DEVELOPMENT AREA)
│   ├── include/            # 49 public API headers
│   ├── mod/                # 182 loadable modules in 15 categories
│   └── [74 core .c files]  # Core FreeSWITCH library implementation
├── libs/                   # Third-party libraries (APR, SRTP, ZRTP, ESL, etc.)
├── conf/                   # Configuration profiles (vanilla, minimal, sbc, etc.)
├── build/                  # Build system files and scripts
├── tests/                  # Unit testing infrastructure
├── docs/                   # Documentation files
├── scripts/                # Utility scripts
├── debian/                 # Debian/Ubuntu packaging
├── docker/                 # Docker configurations
├── w32/                    # Windows-specific files
├── htdocs/                 # Web interface
├── clients/                # Client libraries
├── bootstrap.sh            # Build bootstrap script
├── configure.ac            # Autoconf configuration (80KB)
├── Makefile.am             # Root Automake file (29KB)
└── Freeswitch.2017.sln     # Visual Studio solution (Windows)
```

### Source Directory (`/src/`) - The Heart of FreeSWITCH

The `src/` directory contains all core functionality:

**Core Library Files (74 .c files)**:
- Form `libfreeswitch` - the core FreeSWITCH library
- Largest files:
  - `switch_core_media.c` (530KB) - Media handling
  - `switch_ivr_async.c` (175KB) - Async IVR operations
  - `switch_ivr.c` (140KB) - IVR functionality
  - `switch_core_sqldb.c` (128KB) - SQL database layer

**Key Component Categories**:
- **Channel & Session**: `switch_channel.c`, `switch_core_session.c`, `switch_core_state_machine.c`
- **Media Processing**: `switch_core_media.c`, `switch_core_codec.c`, `switch_rtp.c`, `switch_core_video.c`
- **IVR & Call Control**: `switch_ivr.c`, `switch_ivr_bridge.c`, `switch_ivr_originate.c`
- **Event System**: `switch_event.c`, `switch_core_event_hook.c`
- **Database**: `switch_core_sqldb.c`, `switch_core_db.c`, `switch_odbc.c`
- **Configuration**: `switch_xml.c`, `switch_config.c`, `switch_xml_config.c`
- **Networking**: `switch_rtp.c`, `switch_stun.c`, `switch_nat.c`
- **Utilities**: `switch_utils.c`, `switch_buffer.c`, `switch_hashtable.c`

**Header Files (`/src/include/`)**: 49 public API headers
- `switch.h` - Main header (includes most others)
- `switch_core.h` (117KB) - Core API definitions
- `switch_module_interfaces.h` (33KB) - Module interface definitions
- `switch_ivr.h` (53KB) - IVR API
- Private headers in `include/private/`

---

## Module Architecture

### Module Categories and Organization

FreeSWITCH uses a strict category-based module organization under `/src/mod/`:

#### 1. **Applications** (`/src/mod/applications/`) - 61+ modules
Business logic and high-level call handling features.

**Key Modules**:
- `mod_commands` - CLI and API commands
- `mod_conference` - Conference calling (225KB)
- `mod_voicemail` - Voicemail system
- `mod_dptools` - Dialplan tools
- `mod_callcenter` - Call center features
- `mod_fifo` - Call queuing
- `mod_spandsp` - Fax and modem protocols
- `mod_signalwire` - SignalWire integration
- `mod_httapi` - HTTP-based API

#### 2. **Endpoints** (`/src/mod/endpoints/`) - 16 modules
Protocol implementations and device integrations.

**Key Modules**:
- `mod_sofia` - SIP protocol (largest endpoint, 243KB main file + 8 supporting files)
- `mod_verto` - WebRTC signaling
- `mod_rtc` - Real-Time Communication
- `mod_loopback` - Local testing
- `mod_skinny` - Cisco Skinny protocol
- `mod_portaudio` - Cross-platform audio I/O

#### 3. **Codecs** (`/src/mod/codecs/`) - 20+ modules
Audio and video codec implementations.

**Examples**: `mod_opus`, `mod_g729`, `mod_h26x` (H.264/H.265), `mod_amr`, `mod_silk`, `mod_openh264`

#### 4. **Event Handlers** (`/src/mod/event_handlers/`) - 19 modules
Event distribution, CDR (Call Detail Records), and monitoring.

**Examples**: `mod_event_socket`, `mod_cdr_csv`, `mod_json_cdr`, `mod_event_zmq`, `mod_kazoo`, `mod_rayo`

#### 5. **Formats** (`/src/mod/formats/`) - 15 modules
File format and stream handling.

**Examples**: `mod_sndfile`, `mod_native_file`, `mod_shout`, `mod_tone_stream`, `mod_local_stream`

#### 6. **Languages** (`/src/mod/languages/`) - 8 modules
Scripting language integrations.

**Examples**: `mod_lua`, `mod_python`, `mod_perl`, `mod_java`, `mod_v8` (JavaScript)

#### 7. **Say** (`/src/mod/say/`) - 18 modules
Language-specific text-to-speech and number/date pronunciation.

**Examples**: `mod_say_en`, `mod_say_es`, `mod_say_fr`, `mod_say_de`, `mod_say_zh`, `mod_say_ja`

#### 8. **ASR/TTS** (`/src/mod/asr_tts/`) - 4 modules
Speech recognition and synthesis.

**Examples**: `mod_unimrcp`, `mod_pocketsphinx`, `mod_flite`, `mod_cepstral`

#### 9. **Databases** (`/src/mod/databases/`) - 2 modules
Database connectivity: `mod_pgsql`, `mod_mariadb`

#### 10. **Dialplans** (`/src/mod/dialplans/`) - 2+ modules
Call routing logic: `mod_dialplan_xml`, `mod_dialplan_asterisk`

#### 11-15. **Other Categories**
- **Timers**: `mod_timerfd`, `mod_posix_timer`
- **Loggers**: File and system logging
- **Directories**: `mod_ldap`
- **XML Integrations**: XML configuration sources
- **SDK**: Development templates

### Module File Structure Pattern

Each module follows a consistent pattern:

```
/src/mod/[category]/mod_[name]/
├── mod_[name].c                    # Main implementation
├── mod_[name].h                    # Header (if needed)
├── [additional .c/.h files]        # Supporting files
├── Makefile.am                     # Automake build config
├── mod_[name].2017.vcxproj         # Visual Studio project
└── conf/                           # Default configuration (optional)
```

**Simple Module Example** (`mod_commands`):
```
/src/mod/applications/mod_commands/
├── mod_commands.c     (225KB) - Single main file
└── Makefile.am        (317 bytes)
```

**Complex Module Example** (`mod_sofia`):
```
/src/mod/endpoints/mod_sofia/
├── mod_sofia.c        (243KB) - Main implementation
├── mod_sofia.h        (44KB)  - Header definitions
├── sofia.c            (464KB) - Sofia SIP library wrapper
├── sofia_glue.c       (116KB) - Integration code
├── sofia_presence.c   (171KB) - Presence/subscription
├── sofia_reg.c        (122KB) - Registration handling
├── sip-dig.c          (22KB)  - SIP diagnostics
├── rtp.c              (23KB)  - RTP handling
├── sofia_media.c      (4.9KB) - Media negotiation
├── sofia_json_api.c   (9.2KB) - JSON API
├── Makefile.am
└── conf/              - Configuration templates
```

### Module Code Pattern

Every module must implement this pattern:

```c
#include <switch.h>

/* Module interface declarations */
SWITCH_MODULE_LOAD_FUNCTION(mod_name_load);
SWITCH_MODULE_SHUTDOWN_FUNCTION(mod_name_shutdown);
SWITCH_MODULE_DEFINITION(mod_name, mod_name_load, mod_name_shutdown, NULL);

/* Load function - called when module is loaded */
SWITCH_MODULE_LOAD_FUNCTION(mod_name_load) {
    /* Register interfaces, register callbacks, etc. */
    return SWITCH_STATUS_SUCCESS;
}

/* Shutdown function - called when module is unloaded */
SWITCH_MODULE_SHUTDOWN_FUNCTION(mod_name_shutdown) {
    /* Cleanup, unregister, free resources */
    return SWITCH_STATUS_SUCCESS;
}
```

### Module Interface Registration

Modules register interfaces using function tables:

- **Endpoint modules**: `switch_endpoint_interface_t`
- **Application modules**: `switch_application_interface_t`
- **Codec modules**: `switch_codec_interface_t`
- **Format modules**: `switch_file_interface_t`
- **API commands**: `switch_api_interface_t`
- **Chat applications**: `switch_chat_application_interface_t`

---

## Build System

FreeSWITCH supports **three build systems**:

### 1. Primary: GNU Autotools (Linux/Unix/macOS)

**Key Files**:
- `configure.ac` (80KB) - Autoconf configuration
- `Makefile.am` (29KB) - Root automake file
- `build/modules.conf.in` - Module configuration template
- `build/modmake.rules.in` - Module build rules template
- `bootstrap.sh` - Bootstrap script to run autoconf/automake

**Build Process**:

```bash
# 1. Bootstrap (generates configure script)
./bootstrap.sh

# 2. Configure (generates Makefiles)
./configure [options]
# Common options:
#   --prefix=/usr/local/freeswitch
#   --enable-core-pgsql-support
#   --with-openssl

# 3. Build
make

# 4. Install
sudo make install

# Clean options:
make clean              # Remove build artifacts
make distclean          # Also remove configure output
make maintainer-clean   # Remove all generated files
```

**Module Configuration**:
- File: `modules.conf` (copied from `build/modules.conf.in`)
- Format: Lines with module paths
  - Enabled: `applications/mod_commands`
  - Disabled: `#applications/mod_commands`
- Edit `modules.conf` before running `make` to enable/disable modules

### 2. Secondary: CMake (Limited Support)

**Files**:
- `/src/CMakeLists.txt`
- `/cmake_modules/` - CMake modules

**Status**: Partial/legacy support. Use Autotools as primary method.

### 3. Windows: Visual Studio / MSBuild

**Files**:
- `Freeswitch.2017.sln` - Main solution file
- `Freeswitch.2017.sln.bat` - Batch script
- `mod_[name].2017.vcxproj` - Individual module projects
- `msbuild.cmd` - MSBuild command wrapper
- `/w32/` - Windows-specific files

**Build Process**:
```batch
# Using Visual Studio 2017 or later
msbuild.cmd
# Or open Freeswitch.2017.sln in Visual Studio
```

---

## Coding Conventions

FreeSWITCH has strict coding conventions enforced via `.clang-format`.

### Code Formatting (from `.clang-format`)

**Indentation**:
- **Use TABS** (not spaces) for indentation
- Tab width: 4
- Continuation indent: 4

**Line Length**:
- Column limit: **120 characters**

**Braces**:
- Style: **Linux kernel style**
- Opening brace on same line for functions and control structures

**Spacing**:
- Space before parentheses: Control statements only
- No space in empty parentheses
- Pointer alignment: **Right** (`int *ptr`, not `int* ptr`)

**Other**:
- Allow short functions/blocks on single line
- Align trailing comments
- One empty line maximum between code blocks

### File Naming Conventions

**Source Files**:
- Core library: `switch_*.c` (e.g., `switch_core.c`, `switch_channel.c`)
- Modules: `mod_*.c` (e.g., `mod_sofia.c`, `mod_conference.c`)
- Supporting files: Descriptive names (e.g., `sofia.c`, `sofia_glue.c`)

**Header Files**:
- Public API: `switch_*.h` in `/src/include/`
- Module headers: Co-located with module source
- Private headers: `/src/include/private/`

### Code Patterns

**Memory Management** - Use APR pools:
```c
switch_memory_pool_t *pool;
switch_core_new_memory_pool(&pool);
void *data = switch_core_alloc(pool, size);
// Pool automatically cleaned up
```

**Thread Safety** - Use APR synchronization:
```c
switch_mutex_t *mutex;
switch_mutex_lock(mutex);
// Critical section
switch_mutex_unlock(mutex);
```

**Event System**:
```c
switch_event_t *event;
switch_event_create(&event, SWITCH_EVENT_CHANNEL_CREATE);
switch_event_add_header(event, SWITCH_STACK_BOTTOM, "Channel-Name", name);
switch_event_fire(&event);
```

**State Machine** - Channels use state handlers:
```c
struct switch_state_handler_table {
    switch_state_handler_t on_init;
    switch_state_handler_t on_routing;
    switch_state_handler_t on_execute;
    switch_state_handler_t on_hangup;
    // ...
};
```

### Module Conventions

**Symbol Visibility**:
- Make symbols `static` unless they need to be exported
- Minimize exported symbols

**Whitespace**:
- Use tabs for indentation
- No trailing whitespace
- Add whitespace footer to module files
- Use `M-x whitespace-cleanup` in Emacs or equivalent

**Documentation**:
- Add detailed comments at top of module explaining:
  - What the module does
  - Why it's useful
  - How it works
  - Any unimplemented parts

---

## Development Workflow

### Setting Up for Development

```bash
# 1. Clone repository
git clone https://github.com/signalwire/freeswitch.git
cd freeswitch

# 2. Setup git (configure name/email)
./scripts/setup-git.sh

# 3. Bootstrap build system
./bootstrap.sh

# 4. Configure module list
cp build/modules.conf.in modules.conf
# Edit modules.conf to enable/disable modules

# 5. Configure and build
./configure --prefix=/usr/local/freeswitch
make
sudo make install
```

### Creating a Feature Branch

```bash
# Create a topic/feature branch
git checkout -b myfeature

# Make changes
# Edit files...

# Commit changes
git commit -va

# Review changes
git log -p
```

### Commit Message Guidelines

FreeSWITCH follows **strict commit message conventions**:

**Format**:
```
Short subject line (< 50 chars)

Detailed body explaining the problem, solution, and any behavior
changes. Hard wrap at 68-72 characters. Use present tense,
imperative style.

After appropriate amounts of frobbing, a new variable
`frobbing_done` is set in the caller's channel.

FS-XXXX #resolve
```

**Subject Line**:
- Short (typically < 50 characters)
- Concise description of purpose/effect
- Present tense, imperative style ("Add feature", not "Added feature")

**Body**:
- Hard wrapped to 68-72 characters
- Describe the **problem** being solved
- Explain the **solution**
- Note any **behavior changes**
- Mention new variables, flags, or breaking changes

**JIRA Integration**:
- Add JIRA issue ID (e.g., `FS-XXXX`) to commit body
- Use `#resolve` directive if commit resolves the issue
- Example: `FS-1234 #resolve`

### Pull Request Process

1. **Create JIRA Issue**:
   - Visit https://freeswitch.org/jira
   - Create account and log issue

2. **Fork Repository**:
   - Fork on GitHub: https://github.com/signalwire/freeswitch
   - Add as remote: `git remote add myrepo git@github.com:USERNAME/freeswitch.git`

3. **Push Changes**:
   ```bash
   git push myrepo +HEAD:myfeature
   ```

4. **Create Pull Request**:
   - Follow guide: https://freeswitch.org/confluence/display/FREESWITCH/Pull+Requests
   - Link to JIRA issue

### Important Workflow Rules

**One Issue Per Commit**:
- Address only one logical change per commit
- Separate refactoring, whitespace cleanup, and features
- Use `git rebase -i` to squash mistakes

**Avoid Merges**:
- **Do NOT merge master into your branch**
- Instead, **rebase** onto master before submitting:
  ```bash
  git fetch origin
  git rebase origin/master
  ```
- This keeps history clean for `git-bisect`

**Complete Commits**:
- Each commit should "work" (compile and run)
- If adding a module, include build changes in same commit
- If adding a feature, feature should work after commit

**Clean History**:
- We don't need to see missteps
- Use `git rebase -i` to clean up history
- Should look like you got it right the first time

### New Module Checklist

When creating a new module:

- [ ] Create `Makefile.am` for the module
- [ ] Add module to `configure.ac`
- [ ] Add module to `build/modules.conf.in` (commented out)
- [ ] Add detailed module description in top comments
- [ ] Add whitespace footer to module files
- [ ] Use tabs for indentation
- [ ] Remove trailing whitespace
- [ ] Make unused symbols `static`
- [ ] **Do NOT** add files to `conf/vanilla`
- [ ] Write detailed commit message explaining module

---

## Testing

### Test Infrastructure

**Location**: `/tests/unit/`

**Structure**:
```
tests/unit/
├── conf/                   # Test configurations
├── conf_playsay/           # Say module test configs
├── run-tests.sh            # Main test runner
├── test.sh                 # Test script
├── collect-test-logs.sh    # Log collection
├── Makefile.am             # Test build config
└── [test source files]     # Unit test implementations
```

### Running Tests

```bash
# Build tests
cd tests/unit
make

# Run tests
./run-tests.sh

# Run specific test
./switch_core
./switch_ivr_originate
```

### Test Files

Unit tests exist for major subsystems:
- `switch_console.c` - CLI testing
- `switch_core.c` - Core functionality
- `switch_core_codec.c` - Codec tests
- `switch_core_db.c` - Database tests
- `switch_event.c` - Event system
- `switch_hash.c` - Hash table tests
- `switch_ivr_originate.c` - Call origination
- `switch_rtp.c` - RTP tests
- `switch_xml.c` - XML parsing

### Testing Best Practices

- Run relevant tests before committing
- Add tests for new features
- Ensure tests pass on your platform
- Test with different configurations when applicable

---

## Common Tasks

### Adding a New Module

1. **Create module directory**:
   ```bash
   mkdir -p src/mod/applications/mod_mynewfeature
   cd src/mod/applications/mod_mynewfeature
   ```

2. **Create module source** (`mod_mynewfeature.c`):
   ```c
   #include <switch.h>

   SWITCH_MODULE_LOAD_FUNCTION(mod_mynewfeature_load);
   SWITCH_MODULE_SHUTDOWN_FUNCTION(mod_mynewfeature_shutdown);
   SWITCH_MODULE_DEFINITION(mod_mynewfeature, mod_mynewfeature_load,
                            mod_mynewfeature_shutdown, NULL);

   SWITCH_MODULE_LOAD_FUNCTION(mod_mynewfeature_load) {
       // Register interfaces
       return SWITCH_STATUS_SUCCESS;
   }

   SWITCH_MODULE_SHUTDOWN_FUNCTION(mod_mynewfeature_shutdown) {
       // Cleanup
       return SWITCH_STATUS_SUCCESS;
   }
   ```

3. **Create Makefile.am**:
   ```makefile
   include $(top_srcdir)/build/modmake.rulesam
   MODNAME=mod_mynewfeature

   mod_LTLIBRARIES = mod_mynewfeature.la
   mod_mynewfeature_la_SOURCES = mod_mynewfeature.c
   mod_mynewfeature_la_CFLAGS = $(AM_CFLAGS)
   mod_mynewfeature_la_LIBADD = $(switch_builddir)/libfreeswitch.la
   mod_mynewfeature_la_LDFLAGS = -avoid-version -module -no-undefined -shared
   ```

4. **Add to build system**:
   - Edit `configure.ac`: Add module to appropriate section
   - Edit `build/modules.conf.in`: Add `#applications/mod_mynewfeature`

5. **Rebuild**:
   ```bash
   ./bootstrap.sh
   ./configure
   make
   ```

### Modifying Core Functionality

1. **Locate relevant file** in `/src/`:
   - Channel operations: `switch_channel.c`
   - Media: `switch_core_media.c`
   - Events: `switch_event.c`
   - Database: `switch_core_sqldb.c`

2. **Check header** in `/src/include/`:
   - Public API changes require header updates

3. **Make changes** following coding conventions

4. **Test thoroughly**:
   - Run unit tests
   - Test with sample configurations

### Enabling/Disabling Modules

**Before building**:
```bash
# Edit modules.conf
vim modules.conf

# Enable module (remove #)
applications/mod_conference

# Disable module (add #)
#applications/mod_conference

# Rebuild
make
```

**At runtime** (via configuration):
- Edit `conf/autoload_configs/modules.conf.xml`
- Comment out `<load module="mod_conference"/>` to disable

### Working with Configuration

**Configuration Profiles**: `/conf/`

Most common: `vanilla/` (full-featured default)

**Key configuration files**:
- `freeswitch.xml` - Master config (includes others)
- `vars.xml` - Global variables
- `autoload_configs/` - Module-specific configs
- `dialplan/` - Call routing
- `sip_profiles/` - SIP endpoint profiles
- `directory/` - User directory

**Testing config changes**:
```bash
# Use test profile
./configure --with-confdir=/path/to/freeswitch/conf/testing
```

### Debugging

**Enable debug logging**:
```bash
# At FreeSWITCH console
fsctl loglevel debug

# Or in configuration
<param name="loglevel" value="debug"/>
```

**Common debug techniques**:
- Use `switch_log_printf()` for logging
- GDB for core debugging: `gdb /usr/local/freeswitch/bin/freeswitch`
- Valgrind for memory issues: `valgrind --leak-check=full freeswitch`

---

## Key Files and Locations

### Essential Files to Know

| File | Purpose |
|------|---------|
| `src/switch.c` | Main entry point |
| `src/include/switch.h` | Main header (includes all others) |
| `src/include/switch_core.h` | Core API definitions |
| `src/include/switch_module_interfaces.h` | Module interface definitions |
| `configure.ac` | Autoconf configuration |
| `modules.conf` | Module enable/disable list |
| `build/modules.conf.in` | Module configuration template |
| `build/modmake.rules.in` | Module build rules |
| `.clang-format` | Code formatting rules |
| `docs/SubmittingPatches` | Contribution guidelines |

### Configuration Files

| File | Purpose |
|------|---------|
| `conf/vanilla/freeswitch.xml` | Main config |
| `conf/vanilla/vars.xml` | Global variables |
| `conf/vanilla/autoload_configs/` | Module configs |
| `conf/vanilla/dialplan/` | Call routing |
| `conf/vanilla/sip_profiles/` | SIP profiles |

### Build Artifacts

| Location | Contents |
|----------|----------|
| `/usr/local/freeswitch/bin/` | Binaries (default install) |
| `/usr/local/freeswitch/lib/` | Libraries |
| `/usr/local/freeswitch/mod/` | Installed modules |
| `/usr/local/freeswitch/conf/` | Configuration files |
| `/usr/local/freeswitch/log/` | Log files |

---

## Best Practices

### For AI Assistants

1. **Always check module category** before creating new modules
   - Applications: High-level features
   - Endpoints: Protocol implementations
   - Codecs: Media encoding/decoding
   - Event handlers: Event processing/CDR
   - Formats: File/stream handling

2. **Follow the module pattern** strictly:
   - Use required macros: `SWITCH_MODULE_LOAD_FUNCTION`, etc.
   - Create proper `Makefile.am`
   - Add to `configure.ac` and `modules.conf.in`

3. **Use tabs, not spaces** - This is critical!
   - FreeSWITCH uses tabs for indentation
   - Set your editor to use tabs (width 4)

4. **Keep line length ≤ 120 characters**

5. **Make symbols static** unless they need to be exported
   - Reduces namespace pollution
   - Improves performance

6. **Use APR for cross-platform code**:
   - Memory pools: `switch_core_alloc()`
   - Threads: `switch_thread_*`
   - Mutexes: `switch_mutex_*`
   - File I/O: `switch_file_*`

7. **Check return values** from all FreeSWITCH API calls
   - Most return `switch_status_t`
   - Check for `SWITCH_STATUS_SUCCESS`

8. **Use the event system** for loose coupling
   - Fire events for significant operations
   - Subscribe to events rather than tight coupling

9. **Follow commit message conventions**:
   - Short subject (< 50 chars)
   - Detailed body (wrapped at 68-72 chars)
   - Present tense, imperative mood
   - Link JIRA issues

10. **Test thoroughly before committing**:
    - Run unit tests
    - Test with vanilla configuration
    - Check for memory leaks (valgrind)

### Code Quality

- **No trailing whitespace** - Use `whitespace-cleanup`
- **Consistent formatting** - Use `.clang-format` rules
- **Meaningful names** - Functions, variables should be self-documenting
- **Comments** - Explain *why*, not *what*
- **Error handling** - Always handle errors gracefully
- **Memory safety** - Use APR pools, avoid manual malloc/free
- **Thread safety** - Use mutexes for shared data

### Security Considerations

- **Validate all input** from network, files, user
- **Prevent buffer overflows** - Use safe string functions
- **SQL injection** - Use parameterized queries
- **XML injection** - Sanitize XML input
- **Command injection** - Validate shell command parameters
- **Authentication** - Verify credentials properly
- **Encryption** - Use SRTP for media, TLS for signaling

---

## Additional Resources

### Documentation
- Main docs: https://freeswitch.org/confluence/
- Release notes: https://freeswitch.org/confluence/display/FREESWITCH/Release+Notes
- Pull requests guide: https://freeswitch.org/confluence/display/FREESWITCH/Pull+Requests

### Community
- Slack: https://signalwire.community/
- Mailing list: http://lists.freeswitch.org/mailman/listinfo/freeswitch-users
- Dev mailing list: http://lists.freeswitch.org/mailman/listinfo/freeswitch-dev
- IRC: #freeswitch-dev on freenode.net

### Source Code
- GitHub: https://github.com/signalwire/freeswitch
- Issue tracker: https://freeswitch.org/jira
- SignalWire: https://signalwire.com

---

## Quick Reference

### Module Categories

| Category | Path | Count | Examples |
|----------|------|-------|----------|
| Applications | `src/mod/applications/` | 61+ | commands, conference, voicemail |
| Endpoints | `src/mod/endpoints/` | 16 | sofia, verto, rtc |
| Codecs | `src/mod/codecs/` | 20+ | opus, g729, h26x |
| Event Handlers | `src/mod/event_handlers/` | 19 | event_socket, cdr_csv, json_cdr |
| Formats | `src/mod/formats/` | 15 | sndfile, tone_stream, shout |
| Languages | `src/mod/languages/` | 8 | lua, python, perl, v8 |
| Say | `src/mod/say/` | 18 | say_en, say_es, say_fr |
| ASR/TTS | `src/mod/asr_tts/` | 4 | unimrcp, pocketsphinx |
| Databases | `src/mod/databases/` | 2 | pgsql, mariadb |
| Dialplans | `src/mod/dialplans/` | 2+ | dialplan_xml, dialplan_asterisk |

### Build Commands

```bash
# Initial setup
./bootstrap.sh && ./configure && make

# Rebuild after changes
make && sudo make install

# Clean build
make clean && make

# Full clean (re-configure needed)
make distclean

# Enable module
vim modules.conf  # uncomment module line
make
```

### Common File Locations

```
Source:        /home/user/freeswitch/src/
Headers:       /home/user/freeswitch/src/include/
Modules:       /home/user/freeswitch/src/mod/
Config:        /home/user/freeswitch/conf/vanilla/
Tests:         /home/user/freeswitch/tests/unit/
Install:       /usr/local/freeswitch/ (default)
```

---

**Last Updated**: 2025-11-17

This guide is maintained to help AI assistants understand the FreeSWITCH codebase structure and development practices. For questions or updates, please refer to the FreeSWITCH documentation and community resources.
