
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
 