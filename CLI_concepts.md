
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