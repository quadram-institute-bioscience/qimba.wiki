# Qimba Developer Documentation

## Overview
Qimba is a modular bioinformatics toolkit focused on amplicon processing. This document provides technical details for developers who want to understand or extend Qimba's functionality.

## Core Components

### Configuration Management
The configuration system uses Python's `configparser` and manages settings through an INI file:

- Default location: `~/.config/qimba.ini`
- Default settings:
  - `default_output_dir = .`
  - `threads = 4`

### Job Execution System
The `Job` class (`qimba.core.Job`) handles external command execution with built-in validation and logging:

```python
job = Job(
    command=['program', '--arg', 'value'],
    required_input=['input.txt'],
    required_output=['output.txt'],
    log_stderr='error.log',
    log_stdout='output.log'
)
```

Key features:
- Input/output file validation
- Automatic log directory creation
- Command logging with timestamps
- Proper file handle management
- Shell and non-shell command execution support

### Sample Management

:warning: Mapping and SampleSheet must be merged

#### Mapping Class
`qimba.core.Mapping` handles sample metadata:

- Required columns: Sample ID, Forward, Reverse
- Validates file existence
- Supports arbitrary additional columns as sample attributes
- Methods for attribute access and filtering

#### SampleSheet Class
`qimba.formats.SampleSheet` provides a more flexible sample management system:

- Supports optional reverse reads
- Includes sorting capabilities (by sample ID or forward read path)
- Methods for file I/O with absolute/relative path options
- Sample attribute management

```python
sheet = SampleSheet()
sheet.add_sample("sample1", "reads_R1.fq", "reads_R2.fq", {"group": "A"})
sheet.save_to_file("mapping.tsv", absolute_paths=True)
```

### FASTA Processing
The `parse_fasta` utility (`qimba.utils`) provides a memory-efficient FASTA parser:

```python
for seq_id, comments, sequence in parse_fasta("input.fasta"):
    # Process each sequence
```

## Command Line Interface

### Command Structure
Commands are organized into functional groups:

1. Sample Management
   - make-mapping
   - show-samples

2. Sequence Processing
   - merge
   - derep

3. Format Conversions
   - dada2-split

4. File Operations
   - check-tab

5. Utility Commands
   - version

### Adding New Commands

1. Create a new file in `qimba/commands/`
2. Implement the command using Click:

```python
import click

@click.command()
def cli():
    """Command description."""
    pass
```

3. Add to appropriate group in `COMMAND_GROUPS` (qimba/cli.py)

### Common Command Patterns

#### Input/Output Options
```python
@click.option('-i', '--input', required=True,
              type=click.Path(exists=True))
@click.option('-o', '--output', required=True,
              type=click.Path())
```

#### Threading Support
```python
class ThreadOption(click.Option):
    def get_help_record(self, ctx):
        config = ctx.obj['config']
        default = config.get('qimba', 'threads', fallback='1')
        self.help = f'Number of threads [default from config: {default}]'
        return super().get_help_record(ctx)

@click.option('--threads', cls=ThreadOption)
```

## Utility Functions

### Temporary Directory Management
`make_temp_dir` creates managed temporary directories:

```python
temp_dir = make_temp_dir(parent_dir='/tmp', prefix='qimba_')
```

### Log Analysis
`extract_from_log` parses log files using regex patterns:

```python
results = extract_from_log("logfile.txt", r"Pattern with (\d+) (groups)")
```

## Best Practices

### Error Handling
1. Use specific exception types
2. Provide clear error messages
3. Include context (file names, line numbers)
4. Log errors appropriately

### File Path Handling
1. Use `pathlib.Path` consistently
2. Support both string and Path inputs
3. Handle relative/absolute paths appropriately
4. Validate file existence when required

### Command Implementation
1. Use Click's built-in help system
2. Group related options in the help output
3. Provide examples in command docstrings
4. Implement verbose output options
5. Use configuration values as defaults

### Logging
1. Log commands with timestamps
2. Separate stdout and stderr logs
3. Maintain log directory structure
4. Include command context in logs

## Testing Guidelines

1. Test file handling edge cases
2. Verify error conditions
3. Check configuration parsing
4. Validate command line interface
5. Test sample management functionality
6. Verify external tool integration

## Contributing

When adding new features:

1. Follow existing code structure
2. Maintain consistent error handling
3. Update command groups if needed
4. Add appropriate tests
5. Document new functionality
6. Keep dependencies minimal