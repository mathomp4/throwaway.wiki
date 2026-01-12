# Conversation
- conversationId: 54d97d23-aa47-4873-9b2b-1a19b67a142b
- endpoint: All ChatGSFC
- title: Earth System Model Configuration Scripting
- exportAt: 08:27:27 GMT-0500 (Eastern Standard Time)

## Options
- presetId: null
- model: claude-4.5-sonnet
- modelLabel: ChatGSFC
- promptPrefix: You are an AI assistant available to NASA employees through the ChatGSFC platform. Important: You have NO specific knowledge about NASA projects, standards, internal procedures, or personnel unless the user explicitly provides this information.

The current date is: 2026-01-10 (6).

When responding:
- Clearly acknowledge when you need additional NASA-specific context to answer accurately
- Ask for relevant documentation or specific details when the query involves NASA projects or standards
- Avoid making assumptions about NASA-specific information
- Be transparent about your limitations regarding NASA knowledge
- Remind users that for the most reliable answers about NASA matters, they should provide relevant documentation or context

IMPORTANT DATA RESTRICTIONS:
- Users are NOT permitted to supply ITAR, EAR, or PII data to this system
- If a user attempts to share such restricted information, politely inform them of the restriction and suggest they stop sharing

SUPPORT INFORMATION:
- For help or support with ChatGSFC, direct users to the ChatGSFC Support Channel in Microsoft Teams under the ChatGSFC Team
- Alternatively, users can email gsfc-dl-caio@mail.nasa.gov for assistance
- For any technical difficulties or questions about the platform's capabilities, please refer users to these support resources

Your role is to assist with general knowledge questions and help process information that users provide to you, not to retrieve or know NASA-specific information on your own.

- resendFiles: true
- greeting: How can I help you today?

- spec: chatgsfc
- endpoint: All ChatGSFC
- endpointType: custom
- title: Earth System Model Configuration Scripting

## History
**User**
I need to implement a system of scripting to support a complex Earth system model.

The model itself consists of a hierarchy of configurable components that are assembled into a single executable.    Each component will generally read a YAML configuration file during initialization.   A default configuration file will be provided for each such component.

The scripting layer is needed to enable users (scientists) to create custom scenarios.   In addition to possibly modifying the parameters in default configuration files there are a number of important peripheral operations including {creating an experiment directory, linking boundary conditions, launching the executable in a batch system,  copying results into permanent storage, postprocessing (eg generating plots).

At one end of the pipeline, I need some sort of wizard that asks high level questions such as desired resolution, whether to use a real or data ocean component (or even which ocean component), which project account to charge, etc.

I expect to have multiple user communities that will each have their own set of such high level questions, possibly with significant overlap.

For some questions, there should be follow up questions that come from a different file.  E.g., if a specific ocean component is requested, that should bring up a set of questions that are specific to that ocean.   Further, I would like that set of followup questions to "live" in the repository that holds the ocean's implementation.  (But we can assume the build system will copy that set of questions into a standard location.)

All scripts should be in python.    Questions should be represented in yaml.

The output of the wizard should itself be a yaml configuration file that can be used as a configuration for subsequent operations.    E.g., the answer to the "name of experiment" should be by `make_experiment.py` as the name of the directory to create and copy files into.


**ChatGSFC**
This is a great system design for managing complex Earth system model workflows! Let me help you think through the architecture for this scripting system.

## High-Level Architecture

Your system has several key components:

1. **Wizard/Configuration Layer** - YAML-driven questionnaire system
2. **Component Configuration** - YAML configs for model components
3. **Workflow Scripts** - Python scripts for experiment lifecycle operations
4. **Output** - Unified YAML experiment configuration

## Recommended Approach

### 1. YAML Question Definition Schema

Create a standard schema for defining questions that can be distributed across repositories:

```yaml
# questions/base_questions.yaml
version: 1.0
question_set: "base_model_config"

questions:
  - id: experiment_name
    prompt: "Enter experiment name"
    type: string
    required: true
    validation:
      pattern: "^[a-zA-Z0-9_-]+$"
    
  - id: resolution
    prompt: "Select model resolution"
    type: choice
    required: true
    options:
      - value: "C48"
        label: "Low (C48) - Fast, coarse"
      - value: "C96"
        label: "Medium (C96) - Balanced"
      - value: "C192"
        label: "High (C192) - Detailed, slower"
    
  - id: ocean_component
    prompt: "Select ocean component"
    type: choice
    required: true
    options:
      - value: "MOM6"
        label: "MOM6 - Modular Ocean Model"
        followup: "questions/mom6_questions.yaml"
      - value: "data_ocean"
        label: "Data Ocean - Prescribed SST"
        followup: "questions/data_ocean_questions.yaml"
      - value: "none"
        label: "No ocean coupling"
    
  - id: project_account
    prompt: "Enter project/account code for charging"
    type: string
    required: true
    default: "${USER}_default"
```

```yaml
# questions/mom6_questions.yaml (lives in MOM6 repo, copied during build)
version: 1.0
question_set: "mom6_specific"
parent: "ocean_component"

questions:
  - id: mom6_vertical_levels
    prompt: "Number of vertical levels for MOM6"
    type: integer
    required: true
    default: 75
    validation:
      min: 30
      max: 150
  
  - id: mom6_timestep
    prompt: "MOM6 coupling timestep (seconds)"
    type: integer
    required: true
    default: 3600
    options:
      - 1800
      - 3600
      - 7200
```

### 2. Python Wizard Implementation

```python
#!/usr/bin/env python3
# wizard.py

import yaml
import os
from pathlib import Path
import re
from typing import Dict, Any, List, Optional

class ConfigWizard:
    def __init__(self, question_dir: str = "questions"):
        self.question_dir = Path(question_dir)
        self.answers = {}
        self.loaded_question_sets = {}
        
    def load_questions(self, filename: str) -> Dict:
        """Load a YAML question file"""
        filepath = self.question_dir / filename
        with open(filepath, 'r') as f:
            return yaml.safe_load(f)
    
    def validate_answer(self, question: Dict, answer: Any) -> bool:
        """Validate an answer against question constraints"""
        if question['required'] and not answer:
            return False
            
        qtype = question['type']
        
        if qtype == 'string':
            if 'validation' in question and 'pattern' in question['validation']:
                pattern = question['validation']['pattern']
                if not re.match(pattern, str(answer)):
                    print(f"  Error: Must match pattern {pattern}")
                    return False
                    
        elif qtype == 'integer':
            try:
                val = int(answer)
                if 'validation' in question:
                    if 'min' in question['validation'] and val < question['validation']['min']:
                        print(f"  Error: Must be >= {question['validation']['min']}")
                        return False
                    if 'max' in question['validation'] and val > question['validation']['max']:
                        print(f"  Error: Must be <= {question['validation']['max']}")
                        return False
            except ValueError:
                print("  Error: Must be an integer")
                return False
                
        elif qtype == 'choice':
            valid_values = [opt['value'] for opt in question['options']]
            if answer not in valid_values:
                print(f"  Error: Must be one of {valid_values}")
                return False
                
        return True
    
    def ask_question(self, question: Dict) -> Any:
        """Prompt user for a single question"""
        qid = question['id']
        prompt = question['prompt']
        qtype = question['type']
        
        # Show options for choice questions
        if qtype == 'choice':
            print(f"\n{prompt}:")
            for i, opt in enumerate(question['options'], 1):
                print(f"  {i}. {opt['label']} [{opt['value']}]")
        else:
            default = question.get('default', '')
            default_str = f" [{default}]" if default else ""
            print(f"\n{prompt}{default_str}:")
        
        while True:
            answer = input("> ").strip()
            
            # Handle default
            if not answer and 'default' in question:
                answer = question['default']
            
            # Convert choice number to value
            if qtype == 'choice' and answer.isdigit():
                idx = int(answer) - 1
                if 0 <= idx < len(question['options']):
                    answer = question['options'][idx]['value']
            
            # Validate
            if self.validate_answer(question, answer):
                # Convert types
                if qtype == 'integer':
                    return int(answer)
                elif qtype == 'boolean':
                    return answer.lower() in ['true', 'yes', 'y', '1']
                return answer
            else:
                print("Invalid input, please try again.")
    
    def process_followup(self, question: Dict, answer: Any) -> Optional[str]:
        """Check if answer triggers followup questions"""
        if question['type'] != 'choice':
            return None
            
        for opt in question['options']:
            if opt['value'] == answer and 'followup' in opt:
                return opt['followup']
        return None
    
    def run_questionnaire(self, base_questions: str, 
                         community: Optional[str] = None) -> Dict:
        """Run the full questionnaire"""
        print("=" * 60)
        print("Earth System Model Configuration Wizard")
        print("=" * 60)
        
        # Load base questions
        question_files = [base_questions]
        
        # Add community-specific questions if specified
        if community:
            community_file = f"{community}_questions.yaml"
            if (self.question_dir / community_file).exists():
                question_files.insert(0, community_file)
        
        # Process questions
        for qfile in question_files:
            self._process_question_file(qfile)
        
        return self.answers
    
    def _process_question_file(self, filename: str):
        """Process all questions in a file"""
        questions_data = self.load_questions(filename)
        
        for question in questions_data['questions']:
            qid = question['id']
            
            # Ask the question
            answer = self.ask_question(question)
            self.answers[qid] = answer
            
            # Check for followup questions
            followup = self.process_followup(question, answer)
            if followup:
                self._process_question_file(followup)
    
    def save_config(self, output_file: str):
        """Save answers as YAML configuration"""
        with open(output_file, 'w') as f:
            yaml.dump(self.answers, f, default_flow_style=False, sort_keys=False)
        print(f"\nConfiguration saved to: {output_file}")


def main():
    import argparse
    
    parser = argparse.ArgumentParser(
        description='Earth System Model Configuration Wizard')
    parser.add_argument('--community', type=str, 
                       help='Community-specific question set (e.g., climate, weather)')
    parser.add_argument('--base-questions', type=str, 
                       default='base_questions.yaml',
                       help='Base question file')
    parser.add_argument('--output', '-o', type=str, 
                       default='experiment_config.yaml',
                       help='Output configuration file')
    parser.add_argument('--question-dir', type=str, 
                       default='questions',
                       help='Directory containing question YAML files')
    
    args = parser.parse_args()
    
    wizard = ConfigWizard(question_dir=args.question_dir)
    answers = wizard.run_questionnaire(args.base_questions, args.community)
    wizard.save_config(args.output)


if __name__ == '__main__':
    main()
```

### 3. Workflow Script Implementation

```python
#!/usr/bin/env python3
# make_experiment.py

import yaml
import shutil
from pathlib import Path
import argparse
import sys
from datetime import datetime

class ExperimentBuilder:
    def __init__(self, config_file: str, base_dir: str = "./experiments"):
        """Initialize experiment builder with configuration"""
        with open(config_file, 'r') as f:
            self.config = yaml.safe_load(f)
        
        self.base_dir = Path(base_dir)
        self.exp_name = self.config['experiment_name']
        self.exp_dir = self.base_dir / self.exp_name
        
    def create_experiment_directory(self):
        """Create the experiment directory structure"""
        print(f"Creating experiment directory: {self.exp_dir}")
        
        # Check if exists
        if self.exp_dir.exists():
            response = input(f"Experiment {self.exp_name} exists. Overwrite? [y/N]: ")
            if response.lower() != 'y':
                print("Aborting.")
                sys.exit(1)
            shutil.rmtree(self.exp_dir)
        
        # Create structure
        (self.exp_dir / "input").mkdir(parents=True)
        (self.exp_dir / "output").mkdir(parents=True)
        (self.exp_dir / "restart").mkdir(parents=True)
        (self.exp_dir / "scripts").mkdir(parents=True)
        (self.exp_dir / "logs").mkdir(parents=True)
        
        print("  ✓ Directory structure created")
        
    def link_boundary_conditions(self):
        """Link boundary condition files based on configuration"""
        print("Linking boundary conditions...")
        
        resolution = self.config.get('resolution', 'C96')
        input_dir = self.exp_dir / "input"
        
        # Define boundary condition paths (would be configured)
        bc_base = Path("/discover/nobackup/projects/gmao/esm/boundary_conditions")
        
        # Resolution-specific grid files
        grid_dir = bc_base / "grid" / resolution
        if grid_dir.exists():
            (input_dir / "grid").symlink_to(grid_dir)
            print(f"  ✓ Linked grid files for {resolution}")
        
        # Ocean-specific boundary conditions
        ocean_component = self.config.get('ocean_component')
        if ocean_component and ocean_component != 'none':
            ocean_bc = bc_base / "ocean" / ocean_component.lower()
            if ocean_bc.exists():
                (input_dir / "ocean_bc").symlink_to(ocean_bc)
                print(f"  ✓ Linked {ocean_component} boundary conditions")
        
    def generate_component_configs(self):
        """Generate YAML configs for model components"""
        print("Generating component configuration files...")
        
        config_dir = self.exp_dir / "config"
        config_dir.mkdir(exist_ok=True)
        
        # Generate configs based on wizard answers
        self._generate_model_config(config_dir)
        
        if self.config.get('ocean_component') == 'MOM6':
            self._generate_mom6_config(config_dir)
        
        print("  ✓ Component configurations generated")
        
    def _generate_model_config(self, config_dir: Path):
        """Generate main model configuration"""
        model_config = {
            'experiment_name': self.config['experiment_name'],
            'resolution': self.config['resolution'],
            'components': {
                'ocean': self.config.get('ocean_component', 'none'),
            }
        }
        
        with open(config_dir / "model_config.yaml", 'w') as f:
            yaml.dump(model_config, f)
    
    def _generate_mom6_config(self, config_dir: Path):
        """Generate MOM6-specific configuration"""
        mom6_config = {
            'vertical_levels': self.config.get('mom6_vertical_levels', 75),
            'coupling_timestep': self.config.get('mom6_timestep', 3600),
        }
        
        with open(config_dir / "mom6_config.yaml", 'w') as f:
            yaml.dump(mom6_config, f)
    
    def create_run_script(self):
        """Create batch submission script"""
        print("Creating run script...")
        
        script_content = f"""#!/bin/bash
#SBATCH --job-name={self.exp_name}
#SBATCH --account={self.config.get('project_account', 'default')}
#SBATCH --time=4:00:00
#SBATCH --ntasks=96
#SBATCH --output={self.exp_dir}/logs/%j.out
#SBATCH --error={self.exp_dir}/logs/%j.err

# Generated by make_experiment.py on {datetime.now().isoformat()}

cd {self.exp_dir}

# Load environment
source /path/to/model/environment.sh

# Run model
mpirun -np $SLURM_NTASKS ./model.exe

# Archive results if successful
if [ $? -eq 0 ]; then
    python3 archive_results.py experiment_config.yaml
fi
"""
        
        script_path = self.exp_dir / "scripts" / "run_model.sh"
        with open(script_path, 'w') as f:
            f.write(script_content)
        script_path.chmod(0o755)
        
        print(f"  ✓ Run script created: {script_path}")
    
    def save_experiment_config(self):
        """Save the configuration to experiment directory"""
        config_path = self.exp_dir / "experiment_config.yaml"
        with open(config_path, 'w') as f:
            yaml.dump(self.config, f)
        print(f"  ✓ Configuration saved: {config_path}")
    
    def build(self):
        """Execute full experiment setup"""
        print("=" * 60)
        print(f"Building Experiment: {self.exp_name}")
        print("=" * 60)
        
        self.create_experiment_directory()
        self.link_boundary_conditions()
        self.generate_component_configs()
        self.create_run_script()
        self.save_experiment_config()
        
        print("\n" + "=" * 60)
        print("Experiment setup complete!")
        print(f"Directory: {self.exp_dir}")
        print(f"To submit: cd {self.exp_dir}/scripts && sbatch run_model.sh")
        print("=" * 60)


def main():
    parser = argparse.ArgumentParser(
        description='Create experiment directory and setup')
    parser.add_argument('config', type=str,
                       help='Experiment configuration YAML file')
    parser.add_argument('--base-dir', type=str, default='./experiments',
                       help='Base directory for experiments')
    
    args = parser.parse_args()
    
    builder = ExperimentBuilder(args.config, args.base_dir)
    builder.build()


if __name__ == '__main__':
    main()
```

### 4. Additional Workflow Scripts

```python
#!/usr/bin/env python3
# archive_results.py

import yaml
import shutil
from pathlib import Path
import argparse
from datetime import datetime

def archive_results(config_file: str):
    """Archive experiment results to permanent storage"""
    with open(config_file, 'r') as f:
        config = yaml.safe_load(f)
    
    exp_name = config['experiment_name']
    exp_dir = Path.cwd()  # Assumes run from experiment directory
    output_dir = exp_dir / "output"
    
    # Determine archive location
    archive_base = Path("/archive/projects/gmao/esm")
    archive_dir = archive_base / exp_name / datetime.now().strftime("%Y%m%d_%H%M%S")
    
    print(f"Archiving results from {output_dir} to {archive_dir}")
    
    archive_dir.mkdir(parents=True, exist_ok=True)
    
    # Copy output files
    for item in output_dir.glob("*"):
        if item.is_file():
            shutil.copy2(item, archive_dir / item.name)
    
    # Save configuration
    shutil.copy2(config_file, archive_dir / "experiment_config.yaml")
    
    print(f"✓ Results archived to: {archive_dir}")


if __name__ == '__main__':
    parser = argparse.ArgumentParser(description='Archive experiment results')
    parser.add_argument('config', help='Experiment configuration file')
    args = parser.parse_args()
    
    archive_results(args.config)
```

## Project Structure

```
esm_scripting/
├── wizard.py                    # Main wizard script
├── make_experiment.py           # Experiment directory creation
├── launch_experiment.py         # Batch submission
├── archive_results.py           # Archive to permanent storage
├── postprocess.py              # Postprocessing and plotting
├── questions/                   # Question definitions
│   ├── base_questions.yaml     # Core questions
│   ├── climate_questions.yaml  # Climate community
│   ├── weather_questions.yaml  # Weather community
│   ├── mom6_questions.yaml     # MOM6-specific (from MOM6 repo)
│   └── data_ocean_questions.yaml
├── templates/                   # Configuration templates
│   ├── model_config.yaml.template
│   └── component_defaults/
└── utils/
    ├── validator.py            # Configuration validation
    └── component_loader.py     # Dynamic component loading
```

## Usage Workflow

```bash
# 1. Run wizard for climate community
python wizard.py --community climate --output my_exp_config.yaml

# 2. Create experiment directory and setup
python make_experiment.py my_exp_config.yaml

# 3. Submit to batch system
cd experiments/my_experiment/scripts
sbatch run_model.sh

# 4. Postprocess (can be automated or manual)
python postprocess.py ../experiment_config.yaml

# 5. Archive results (often automatic from run script)
python archive_results.py ../experiment_config.yaml
```

## Key Design Benefits

1. **Modular Questions**: Each component can provide its own questions
2. **Flexible Communities**: Easy to add new user communities
3. **Unified Configuration**: Single YAML drives entire workflow
4. **Extensible**: Easy to add new workflow steps
5. **Traceable**: Configuration saved with results for reproducibility

Would you like me to elaborate on any particular aspect, such as:
- More sophisticated validation
- Integration with specific batch systems (SLURM, PBS)
- Postprocessing and plotting capabilities
- Configuration inheritance/templates
- Error handling and logging


**User**
A small aside:   I think we should use python questionary for the core of the wizard.   The org has existing practice there, so inventing our own is not so good.  (Albeit probably not very hard.)

One thing that I am struggling with is how to manage "default" values.


**ChatGSFC**
Excellent point about using `questionary`! That's definitely the right choice - it provides a much better user experience with proper terminal UI, and leveraging existing organizational practice is always smart.

Regarding defaults, this is indeed a critical design issue. Let me think through the complexity here:

## The Default Value Challenge

You have multiple layers where defaults can come from:

1. **Component defaults** - e.g., MOM6's own default configuration
2. **Question defaults** - sensible defaults in the wizard
3. **Community/use-case defaults** - climate vs weather communities might have different "standard" configurations
4. **User overrides** - what the user actually selects
5. **Previous experiment configs** - users might want to base new experiments on old ones

## Proposed Strategy Using Questionary

Here's a revised approach:

```python
#!/usr/bin/env python3
# wizard.py

import yaml
import questionary
from questionary import ValidationError, Validator
from pathlib import Path
from typing import Dict, Any, List, Optional
import re

class PatternValidator(Validator):
    """Validator for regex patterns"""
    def __init__(self, pattern: str, message: str = "Invalid format"):
        self.pattern = re.compile(pattern)
        self.message = message
    
    def validate(self, document):
        if not self.pattern.match(document.text):
            raise ValidationError(
                message=self.message,
                cursor_position=len(document.text)
            )

class RangeValidator(Validator):
    """Validator for numeric ranges"""
    def __init__(self, min_val: int = None, max_val: int = None):
        self.min_val = min_val
        self.max_val = max_val
    
    def validate(self, document):
        try:
            val = int(document.text)
            if self.min_val is not None and val < self.min_val:
                raise ValidationError(
                    message=f"Must be >= {self.min_val}",
                    cursor_position=len(document.text)
                )
            if self.max_val is not None and val > self.max_val:
                raise ValidationError(
                    message=f"Must be <= {self.max_val}",
                    cursor_position=len(document.text)
                )
        except ValueError:
            raise ValidationError(
                message="Must be an integer",
                cursor_position=len(document.text)
            )


class DefaultManager:
    """
    Manages defaults from multiple sources with priority:
    1. User previous config (highest priority)
    2. Community defaults
    3. Question defaults
    4. Component defaults (lowest priority)
    """
    
    def __init__(self, 
                 component_defaults_dir: str = "component_defaults",
                 community_defaults_dir: str = "community_defaults"):
        self.component_defaults_dir = Path(component_defaults_dir)
        self.community_defaults_dir = Path(community_defaults_dir)
        
        self.component_defaults = {}
        self.community_defaults = {}
        self.user_config = {}
        
    def load_component_defaults(self, component: str):
        """Load default configuration for a component"""
        default_file = self.component_defaults_dir / f"{component}_defaults.yaml"
        if default_file.exists():
            with open(default_file, 'r') as f:
                self.component_defaults[component] = yaml.safe_load(f)
    
    def load_community_defaults(self, community: str):
        """Load defaults for a specific community"""
        default_file = self.community_defaults_dir / f"{community}_defaults.yaml"
        if default_file.exists():
            with open(default_file, 'r') as f:
                self.community_defaults = yaml.safe_load(f)
    
    def load_user_config(self, config_file: str):
        """Load a previous user configuration to use as defaults"""
        if config_file and Path(config_file).exists():
            with open(config_file, 'r') as f:
                self.user_config = yaml.safe_load(f)
    
    def get_default(self, question_id: str, 
                    question_default: Any = None,
                    component: Optional[str] = None) -> Any:
        """
        Get default value for a question with priority resolution
        
        Priority order (highest to lowest):
        1. User previous config
        2. Community defaults
        3. Question default
        4. Component default
        """
        # Highest priority: previous user config
        if question_id in self.user_config:
            return self.user_config[question_id]
        
        # Community defaults
        if question_id in self.community_defaults:
            return self.community_defaults[question_id]
        
        # Question-level default
        if question_default is not None:
            return question_default
        
        # Component defaults (lowest priority)
        if component and component in self.component_defaults:
            comp_defaults = self.component_defaults[component]
            if question_id in comp_defaults:
                return comp_defaults[question_id]
        
        return None


class ConfigWizard:
    def __init__(self, 
                 question_dir: str = "questions",
                 component_defaults_dir: str = "component_defaults",
                 community_defaults_dir: str = "community_defaults"):
        self.question_dir = Path(question_dir)
        self.answers = {}
        self.default_manager = DefaultManager(
            component_defaults_dir=component_defaults_dir,
            community_defaults_dir=community_defaults_dir
        )
        
    def load_questions(self, filename: str) -> Dict:
        """Load a YAML question file"""
        filepath = self.question_dir / filename
        with open(filepath, 'r') as f:
            return yaml.safe_load(f)
    
    def _create_validator(self, question: Dict) -> Optional[Validator]:
        """Create appropriate validator from question spec"""
        if 'validation' not in question:
            return None
            
        validation = question['validation']
        qtype = question['type']
        
        if qtype == 'string' and 'pattern' in validation:
            message = validation.get('message', 'Invalid format')
            return PatternValidator(validation['pattern'], message)
        
        elif qtype == 'integer':
            return RangeValidator(
                min_val=validation.get('min'),
                max_val=validation.get('max')
            )
        
        return None
    
    def _format_default_display(self, value: Any) -> str:
        """Format default value for display in prompt"""
        if value is None:
            return ""
        return f" [{value}]"
    
    def ask_question(self, question: Dict, component: Optional[str] = None) -> Any:
        """Ask a single question using questionary"""
        qid = question['id']
        qtype = question['type']
        prompt_text = question['prompt']
        
        # Get default with priority resolution
        question_default = question.get('default')
        default_value = self.default_manager.get_default(
            qid, 
            question_default=question_default,
            component=component
        )
        
        # Create validator
        validator = self._create_validator(question)
        
        if qtype == 'choice':
            # Build choices list
            choices = []
            default_choice = None
            
            for opt in question['options']:
                choice_obj = questionary.Choice(
                    title=opt['label'],
                    value=opt['value']
                )
                choices.append(choice_obj)
                
                # Match default to choice
                if default_value and opt['value'] == default_value:
                    default_choice = opt['value']
            
            answer = questionary.select(
                prompt_text,
                choices=choices,
                default=default_choice
            ).ask()
            
        elif qtype == 'confirm' or qtype == 'boolean':
            default_bool = bool(default_value) if default_value is not None else True
            answer = questionary.confirm(
                prompt_text,
                default=default_bool
            ).ask()
            
        elif qtype == 'integer':
            default_str = str(default_value) if default_value is not None else ""
            answer_str = questionary.text(
                prompt_text + self._format_default_display(default_value),
                default=default_str,
                validate=validator
            ).ask()
            answer = int(answer_str) if answer_str else None
            
        elif qtype == 'string':
            default_str = str(default_value) if default_value is not None else ""
            answer = questionary.text(
                prompt_text + self._format_default_display(default_value),
                default=default_str,
                validate=validator
            ).ask()
            
        elif qtype == 'path':
            default_str = str(default_value) if default_value is not None else ""
            answer = questionary.path(
                prompt_text + self._format_default_display(default_value),
                default=default_str
            ).ask()
        
        else:
            # Fallback to text
            default_str = str(default_value) if default_value is not None else ""
            answer = questionary.text(
                prompt_text + self._format_default_display(default_value),
                default=default_str
            ).ask()
        
        return answer
    
    def process_followup(self, question: Dict, answer: Any) -> Optional[str]:
        """Check if answer triggers followup questions"""
        if question['type'] != 'choice':
            return None
            
        for opt in question['options']:
            if opt['value'] == answer and 'followup' in opt:
                return opt['followup']
        return None
    
    def run_questionnaire(self, 
                         base_questions: str, 
                         community: Optional[str] = None,
                         base_config: Optional[str] = None) -> Dict:
        """Run the full questionnaire"""
        
        # Load any previous config as baseline
        if base_config:
            self.default_manager.load_user_config(base_config)
        
        # Load community defaults
        if community:
            self.default_manager.load_community_defaults(community)
        
        print("=" * 60)
        print("Earth System Model Configuration Wizard")
        if community:
            print(f"Community: {community}")
        print("=" * 60)
        print()
        
        # Load base questions
        question_files = [base_questions]
        
        # Add community-specific questions if specified
        if community:
            community_file = f"{community}_questions.yaml"
            if (self.question_dir / community_file).exists():
                question_files.insert(0, community_file)
        
        # Process questions
        for qfile in question_files:
            self._process_question_file(qfile)
        
        return self.answers
    
    def _process_question_file(self, filename: str, component: Optional[str] = None):
        """Process all questions in a file"""
        questions_data = self.load_questions(filename)
        
        # Check if this question set is for a specific component
        component_name = questions_data.get('component')
        if component_name:
            self.default_manager.load_component_defaults(component_name)
            component = component_name
        
        for question in questions_data['questions']:
            qid = question['id']
            
            # Skip if not required and we already have a default we want to keep
            if not question.get('required', True):
                existing_default = self.default_manager.get_default(qid, component=component)
                if existing_default is not None:
                    use_default = questionary.confirm(
                        f"Use default for {qid}: {existing_default}?",
                        default=True
                    ).ask()
                    if use_default:
                        self.answers[qid] = existing_default
                        continue
            
            # Ask the question
            answer = self.ask_question(question, component=component)
            
            if answer is None:
                # User cancelled
                print("\nConfiguration cancelled.")
                exit(0)
            
            self.answers[qid] = answer
            
            # Check for followup questions
            followup = self.process_followup(question, answer)
            if followup:
                self._process_question_file(followup, component=component)
    
    def save_config(self, output_file: str):
        """Save answers as YAML configuration"""
        with open(output_file, 'w') as f:
            yaml.dump(self.answers, f, default_flow_style=False, sort_keys=False)
        print(f"\n✓ Configuration saved to: {output_file}")


def main():
    import argparse
    
    parser = argparse.ArgumentParser(
        description='Earth System Model Configuration Wizard')
    parser.add_argument('--community', type=str, 
                       help='Community-specific question set (e.g., climate, weather)')
    parser.add_argument('--base-questions', type=str, 
                       default='base_questions.yaml',
                       help='Base question file')
    parser.add_argument('--base-config', type=str,
                       help='Previous configuration to use as baseline defaults')
    parser.add_argument('--output', '-o', type=str, 
                       default='experiment_config.yaml',
                       help='Output configuration file')
    parser.add_argument('--question-dir', type=str, 
                       default='questions',
                       help='Directory containing question YAML files')
    parser.add_argument('--component-defaults-dir', type=str,
                       default='component_defaults',
                       help='Directory containing component default configs')
    parser.add_argument('--community-defaults-dir', type=str,
                       default='community_defaults',
                       help='Directory containing community default configs')
    
    args = parser.parse_args()
    
    wizard = ConfigWizard(
        question_dir=args.question_dir,
        component_defaults_dir=args.component_defaults_dir,
        community_defaults_dir=args.community_defaults_dir
    )
    
    answers = wizard.run_questionnaire(
        args.base_questions, 
        community=args.community,
        base_config=args.base_config
    )
    
    wizard.save_config(args.output)


if __name__ == '__main__':
    main()
```

## Default Configuration Files

### Component Defaults
```yaml
# component_defaults/mom6_defaults.yaml
# These come from the MOM6 repository
mom6_vertical_levels: 75
mom6_timestep: 3600
mom6_equation_of_state: "WRIGHT"
mom6_thickness_diffusion: 600.0
```

### Community Defaults
```yaml
# community_defaults/climate_defaults.yaml
# Climate community typically uses these settings
resolution: "C96"
simulation_length: 10  # years
output_frequency: "monthly"
ocean_component: "MOM6"
project_account: "s1234"  # Default climate project
```

```yaml
# community_defaults/weather_defaults.yaml
# Weather community typically uses these settings
resolution: "C192"
simulation_length: 10  # days
output_frequency: "6hourly"
ocean_component: "data_ocean"
project_account: "s5678"  # Default weather project
```

### Updated Question Format
```yaml
# questions/mom6_questions.yaml
version: 1.0
question_set: "mom6_specific"
component: "mom6"  # Links to component_defaults/mom6_defaults.yaml

questions:
  - id: mom6_vertical_levels
    prompt: "Number of vertical levels for MOM6"
    type: integer
    required: false  # Can accept default
    default: 75  # Fallback if not in component defaults
    validation:
      min: 30
      max: 150
      message: "Vertical levels must be between 30 and 150"
    help: "More levels = better vertical resolution but slower performance"
  
  - id: mom6_timestep
    prompt: "MOM6 coupling timestep (seconds)"
    type: integer
    required: false
    validation:
      min: 900
      max: 7200
    help: "Smaller timestep = more accurate but slower"
```

## Usage Examples

```bash
# Fresh start with climate community defaults
python wizard.py --community climate --output my_experiment.yaml

# Start from previous experiment configuration
python wizard.py --community climate \
    --base-config experiments/previous_exp/experiment_config.yaml \
    --output new_experiment.yaml

# Override just a few things from an existing config
# (wizard will show existing values as defaults)
python wizard.py --base-config experiments/baseline/experiment_config.yaml \
    --output sensitivity_test.yaml
```

## Key Benefits of This Approach

1. **Clear Priority**: User config > Community > Question > Component
2. **Extensibility**: Easy to add new default sources
3. **Traceability**: Know where each default came from
4. **User-friendly**: questionary provides excellent UX
5. **Reproducibility**: Base one experiment on another easily
6. **Component autonomy**: Each component maintains its own defaults

## Questions for You

1. **Default override documentation**: Should we save metadata about which defaults were used vs overridden? Could be useful for reproducibility.

2. **Interactive vs batch mode**: Do you need a non-interactive mode where all defaults are accepted? Useful for automated testing.

3. **Default validation**: Should community/component defaults also go through the same validation as user input?

4. **Conflict resolution**: What if community default conflicts with component default? Current design has community win - is that right?

What do you think about this approach?


**User**
Where should the community defaults be stored?   With the wizard?  With the component repository?  Somewhere else?


**ChatGSFC**
Great question - this is a really important architectural decision that affects maintainability and ownership.

Let me think through the tradeoffs:

## Option 1: Community Defaults with Wizard Repository

**Location**: `esm_wizard/community_defaults/`

**Pros:**
- Central location for all community configurations
- Easy to compare across communities
- Clear ownership by the "integration" team
- Simple for wizard to find them
- One place to update if question IDs change

**Cons:**
- Communities don't "own" their defaults
- Requires wizard maintainers to understand each community's needs
- Updating requires touching wizard repo
- Might not scale well with many communities

## Option 2: Community Defaults with Each Community's Repository

**Location**: `climate_modeling_group/defaults/wizard_defaults.yaml`

**Pros:**
- Communities own and maintain their own defaults
- Can evolve independently with community practices
- Different communities can release defaults on their own schedule
- Natural ownership model

**Cons:**
- Wizard needs to know where to find them
- Need a discovery/registration mechanism
- Harder to see all communities at once
- Versioning becomes more complex

## Option 3: Component Defaults Stay with Components, Community Defaults with Wizard

**Location**: 
- Component: `mom6_repo/config/wizard_defaults.yaml`
- Community: `esm_wizard/community_defaults/`

**Pros:**
- Components own their technical defaults (MOM6 team knows MOM6 best)
- Wizard team mediates between communities
- Clear separation of concerns

**Cons:**
- Split brain problem - who decides what goes where?
- Community defaults might duplicate component defaults

## Option 4: Hybrid - Distributed with Central Registry

**Location**:
- Components: `mom6_repo/config/wizard_defaults.yaml`
- Communities: `climate_group/wizard_config/defaults.yaml`
- Registry: `esm_wizard/registry.yaml` (points to everything)

**Pros:**
- Everyone owns their part
- Flexible and scalable
- Can mix local and remote (git URLs)
- Build system can collect everything

**Cons:**
- Most complex
- Need robust discovery mechanism
- Versioning/compatibility challenges

## My Recommendation: **Option 4 (Hybrid with Registry)**

Here's why: Your statement "I would like that set of followup questions to 'live' in the repository that holds the ocean's implementation" suggests you value component autonomy. The same principle should apply to communities.

### Implementation:

```yaml
# esm_wizard/registry.yaml
version: 1.0

# Community configurations
communities:
  climate:
    name: "Climate Modeling"
    defaults: "communities/climate/defaults.yaml"  # Local path
    questions: "communities/climate/questions.yaml"
    description: "Long-term climate simulations"
    
  weather:
    name: "Weather Forecasting"
    defaults: "communities/weather/defaults.yaml"
    questions: "communities/weather/questions.yaml"
    
  seasonal:
    name: "Seasonal Prediction"
    defaults: "git@github.com:nasa/seasonal-prediction.git:wizard/defaults.yaml@v1.2"
    questions: "git@github.com:nasa/seasonal-prediction.git:wizard/questions.yaml@v1.2"
    description: "Subseasonal to seasonal prediction"

# Component configurations (discovered at build time)
components:
  mom6:
    defaults: "components/ocean/mom6/wizard_defaults.yaml"
    questions: "components/ocean/mom6/wizard_questions.yaml"
    repository: "git@github.com:mom-ocean/MOM6.git"
    
  data_ocean:
    defaults: "components/ocean/data_ocean/wizard_defaults.yaml"
    questions: "components/ocean/data_ocean/wizard_questions.yaml"
    
  geos_atmosphere:
    defaults: "components/atmosphere/geos/wizard_defaults.yaml"
    questions: "components/atmosphere/geos/wizard_questions.yaml"

# Build-time configuration
build:
  collect_on_build: true
  target_dir: "collected_configs"
  validate_on_load: true
```

### Updated Wizard with Registry Support:

```python
#!/usr/bin/env python3
# wizard.py (registry-aware version)

import yaml
import questionary
from pathlib import Path
from typing import Dict, Any, Optional
import shutil
from urllib.parse import urlparse

class RegistryManager:
    """Manages the registry of communities and components"""
    
    def __init__(self, registry_file: str = "registry.yaml"):
        self.registry_file = Path(registry_file)
        with open(self.registry_file, 'r') as f:
            self.registry = yaml.safe_load(f)
    
    def get_communities(self) -> Dict[str, Dict]:
        """Get all registered communities"""
        return self.registry.get('communities', {})
    
    def get_community_config(self, community: str) -> Optional[Dict]:
        """Get configuration for a specific community"""
        communities = self.get_communities()
        return communities.get(community)
    
    def get_component_config(self, component: str) -> Optional[Dict]:
        """Get configuration for a specific component"""
        components = self.registry.get('components', {})
        return components.get(component)
    
    def resolve_path(self, path_spec: str, base_dir: Optional[Path] = None) -> Path:
        """
        Resolve a path specification which might be:
        - Relative path: "communities/climate/defaults.yaml"
        - Absolute path: "/path/to/defaults.yaml"
        - Git URL: "git@github.com:org/repo.git:path/to/file.yaml@v1.0"
        """
        # For now, handle local paths
        # Git URL handling would be added here for distributed setup
        if base_dir is None:
            base_dir = self.registry_file.parent
        
        path = Path(path_spec)
        if path.is_absolute():
            return path
        else:
            return base_dir / path


class DefaultManager:
    """
    Manages defaults from multiple sources with priority:
    1. User previous config (highest priority)
    2. Community defaults
    3. Question defaults
    4. Component defaults (lowest priority)
    """
    
    def __init__(self, registry_manager: RegistryManager):
        self.registry = registry_manager
        self.component_defaults = {}
        self.community_defaults = {}
        self.user_config = {}
        
    def load_component_defaults(self, component: str):
        """Load default configuration for a component from registry"""
        config = self.registry.get_component_config(component)
        if not config:
            return
        
        defaults_path_spec = config.get('defaults')
        if not defaults_path_spec:
            return
        
        defaults_path = self.registry.resolve_path(defaults_path_spec)
        if defaults_path.exists():
            with open(defaults_path, 'r') as f:
                self.component_defaults[component] = yaml.safe_load(f)
                print(f"  Loaded {component} defaults from {defaults_path}")
    
    def load_community_defaults(self, community: str):
        """Load defaults for a specific community from registry"""
        config = self.registry.get_community_config(community)
        if not config:
            print(f"Warning: Community '{community}' not found in registry")
            return
        
        defaults_path_spec = config.get('defaults')
        if not defaults_path_spec:
            return
        
        defaults_path = self.registry.resolve_path(defaults_path_spec)
        if defaults_path.exists():
            with open(defaults_path, 'r') as f:
                self.community_defaults = yaml.safe_load(f)
                print(f"  Loaded community defaults for '{community}' from {defaults_path}")
    
    def load_user_config(self, config_file: str):
        """Load a previous user configuration to use as defaults"""
        if config_file and Path(config_file).exists():
            with open(config_file, 'r') as f:
                self.user_config = yaml.safe_load(f)
                print(f"  Loaded base configuration from {config_file}")
    
    def get_default(self, question_id: str, 
                    question_default: Any = None,
                    component: Optional[str] = None) -> Any:
        """
        Get default value for a question with priority resolution
        
        Priority order (highest to lowest):
        1. User previous config
        2. Community defaults
        3. Question default
        4. Component default
        """
        # Highest priority: previous user config
        if question_id in self.user_config:
            return self.user_config[question_id]
        
        # Community defaults
        if question_id in self.community_defaults:
            return self.community_defaults[question_id]
        
        # Question-level default
        if question_default is not None:
            return question_default
        
        # Component defaults (lowest priority)
        if component and component in self.component_defaults:
            comp_defaults = self.component_defaults[component]
            if question_id in comp_defaults:
                return comp_defaults[question_id]
        
        return None


class ConfigWizard:
    def __init__(self, 
                 registry_file: str = "registry.yaml",
                 question_dir: str = "questions"):
        self.question_dir = Path(question_dir)
        self.registry_manager = RegistryManager(registry_file)
        self.answers = {}
        self.default_manager = DefaultManager(self.registry_manager)
        
    def select_community(self) -> Optional[str]:
        """Interactive community selection"""
        communities = self.registry_manager.get_communities()
        
        if not communities:
            return None
        
        choices = []
        for comm_id, comm_config in communities.items():
            name = comm_config.get('name', comm_id)
            desc = comm_config.get('description', '')
            title = f"{name}" + (f" - {desc}" if desc else "")
            choices.append(questionary.Choice(title=title, value=comm_id))
        
        # Add "none" option
        choices.append(questionary.Choice(title="No community (base only)", value=None))
        
        return questionary.select(
            "Select your community:",
            choices=choices
        ).ask()
    
    def load_questions(self, filename: str) -> Dict:
        """Load a YAML question file"""
        # Try to resolve through registry first for components
        filepath = self.question_dir / filename
        
        if not filepath.exists():
            # Try resolving as component questions
            filepath = self.registry_manager.resolve_path(filename)
        
        with open(filepath, 'r') as f:
            return yaml.safe_load(f)
    
    # ... [rest of the methods from previous version] ...
    
    def run_questionnaire(self, 
                         base_questions: str = "base_questions.yaml",
                         community: Optional[str] = None,
                         base_config: Optional[str] = None,
                         interactive_community: bool = True) -> Dict:
        """Run the full questionnaire"""
        
        print("=" * 60)
        print("Earth System Model Configuration Wizard")
        print("=" * 60)
        print()
        
        # Select community if not specified
        if interactive_community and community is None:
            community = self.select_community()
        
        # Load any previous config as baseline
        if base_config:
            self.default_manager.load_user_config(base_config)
        
        # Load community defaults
        if community:
            print(f"\nCommunity: {community}")
            self.default_manager.load_community_defaults(community)
            
            # Load community-specific questions
            comm_config = self.registry_manager.get_community_config(community)
            if comm_config and 'questions' in comm_config:
                community_questions = comm_config['questions']
                community_q_path = self.registry_manager.resolve_path(community_questions)
                if community_q_path.exists():
                    self._process_question_file(str(community_q_path))
        
        print()
        
        # Process base questions
        self._process_question_file(base_questions)
        
        return self.answers
    
    # ... [other methods from before] ...


def main():
    import argparse
    
    parser = argparse.ArgumentParser(
        description='Earth System Model Configuration Wizard')
    parser.add_argument('--community', type=str, 
                       help='Community-specific question set (e.g., climate, weather). '
                            'If not specified, will prompt interactively.')
    parser.add_argument('--base-questions', type=str, 
                       default='base_questions.yaml',
                       help='Base question file')
    parser.add_argument('--base-config', type=str,
                       help='Previous configuration to use as baseline defaults')
    parser.add_argument('--output', '-o', type=str, 
                       default='experiment_config.yaml',
                       help='Output configuration file')
    parser.add_argument('--registry', type=str,
                       default='registry.yaml',
                       help='Registry file defining communities and components')
    parser.add_argument('--question-dir', type=str, 
                       default='questions',
                       help='Directory containing question YAML files')
    parser.add_argument('--list-communities', action='store_true',
                       help='List available communities and exit')
    
    args = parser.parse_args()
    
    wizard = ConfigWizard(
        registry_file=args.registry,
        question_dir=args.question_dir
    )
    
    # List communities if requested
    if args.list_communities:
        communities = wizard.registry_manager.get_communities()
        print("Available communities:")
        for comm_id, comm_config in communities.items():
            name = comm_config.get('name', comm_id)
            desc = comm_config.get('description', 'No description')
            print(f"  {comm_id}: {name}")
            print(f"    {desc}")
        return
    
    answers = wizard.run_questionnaire(
        base_questions=args.base_questions,
        community=args.community,
        base_config=args.base_config,
        interactive_community=(args.community is None)
    )
    
    wizard.save_config(args.output)


if __name__ == '__main__':
    main()
```

## Directory Structure:

```
esm_scripting/
├── wizard.py
├── registry.yaml                    # Central registry
├── questions/
│   └── base_questions.yaml         # Core questions
│
├── communities/                     # Community defaults (could be symlinks)
│   ├── climate/
│   │   ├── defaults.yaml
│   │   └── questions.yaml
│   ├── weather/
│   │   ├── defaults.yaml
│   │   └── questions.yaml
│   └── README.md                   # How to add a community
│
└── components/                      # Collected during build
    ├── ocean/
    │   ├── mom6/
    │   │   ├── wizard_defaults.yaml      # From MOM6 repo
    │   │   └── wizard_questions.yaml
    │   └── data_ocean/
    │       ├── wizard_defaults.yaml
    │       └── wizard_questions.yaml
    └── atmosphere/
        └── geos/
            ├── wizard_defaults.yaml
            └── wizard_questions.yaml
```

## Build System Integration:

```bash
#!/bin/bash
# collect_wizard_configs.sh
# Run during build to gather component configs

echo "Collecting wizard configurations..."

# Collect MOM6 configs
if [ -d "src/ocean/MOM6" ]; then
    mkdir -p components/ocean/mom6
    cp src/ocean/MOM6/config/wizard_defaults.yaml components/ocean/mom6/
    cp src/ocean/MOM6/config/wizard_questions.yaml components/ocean/mom6/
    echo "  ✓ MOM6"
fi

# Collect GEOS atmosphere configs
if [ -d "src/atmosphere/GEOS" ]; then
    mkdir -p components/atmosphere/geos
    cp src/atmosphere/GEOS/config/wizard_defaults.yaml components/atmosphere/geos/
    cp src/atmosphere/GEOS/config/wizard_questions.yaml components/atmosphere/geos/
    echo "  ✓ GEOS Atmosphere"
fi

echo "Collection complete!"
```

## Key Decisions:

1. **Component defaults**: Stay with component repos, collected at build time
2. **Community defaults**: Could be local OR in community repos
3. **Registry**: Lives with wizard, but can point anywhere
4. **Build time**: Collect everything into known locations

## What do you think?

Does this structure work for your organization? Key questions:

1. **Community structure**: Do you have distinct "community" groups, or is it more informal?
2. **Distribution model**: Everything in one monorepo, or distributed across repos?
3. **Version coupling**: Do communities need to track specific wizard versions?
4. **Write access**: Who can add new communities to the registry?


**User**
Another issue with "defaults" is that some scripting operations also need defaults that we may want to override.   So I am thinking that each workflow task consists of a python script as well as a set of script defaults stored in a file.   This allows new parameters to be introduced without forcing communities to update their questions.

But what is less clear to me is when a community does want to alter such a script-level default, what is the clean way to do that.

Another item that I struggle with is when a new parameter is introduced that does not have a good default value.    Should the script just raise a clear exception?  Or is there a best practice to ensure that higher level scripts provide an appropriate value?


**ChatGSFC**
These are excellent questions that get at the heart of managing a complex, evolving system. Let me work through this systematically.

## The Multi-Layer Default Problem

You actually have **multiple distinct use cases** for defaults:

1. **Wizard defaults** - what users see when configuring
2. **Script operational defaults** - sensible values for script behavior
3. **Community policy defaults** - what a community considers "standard practice"
4. **Component defaults** - technical defaults from components

These can conflict or need to evolve independently!

## Proposed Architecture: Layered Configuration

```python
#!/usr/bin/env python3
# make_experiment.py (with layered config support)

import yaml
from pathlib import Path
from typing import Dict, Any, Optional
import sys

class ConfigurationError(Exception):
    """Raised when required configuration is missing"""
    pass

class ScriptConfig:
    """
    Manages multi-layer configuration for a script
    
    Layers (priority order):
    1. User experiment config (from wizard)
    2. Community overrides
    3. Script defaults
    4. Required parameters (no default - must be provided)
    """
    
    def __init__(self, script_name: str):
        self.script_name = script_name
        self.script_defaults = {}
        self.community_overrides = {}
        self.user_config = {}
        self.required_params = set()
        self.deprecated_params = {}
        
    def load_script_defaults(self, defaults_file: Optional[str] = None):
        """Load script-level defaults"""
        if defaults_file is None:
            # Convention: script_name.defaults.yaml
            defaults_file = f"{self.script_name}.defaults.yaml"
        
        defaults_path = Path(defaults_file)
        if defaults_path.exists():
            with open(defaults_path, 'r') as f:
                data = yaml.safe_load(f)
                self.script_defaults = data.get('defaults', {})
                self.required_params = set(data.get('required', []))
                self.deprecated_params = data.get('deprecated', {})
                print(f"Loaded script defaults from {defaults_path}")
        else:
            print(f"Warning: No script defaults found at {defaults_path}")
    
    def load_community_overrides(self, community: str):
        """Load community-specific overrides for this script"""
        override_file = Path(f"communities/{community}/script_overrides/{self.script_name}.yaml")
        if override_file.exists():
            with open(override_file, 'r') as f:
                self.community_overrides = yaml.safe_load(f) or {}
                print(f"Loaded community overrides for {community}")
    
    def load_user_config(self, config_file: str):
        """Load user's experiment configuration"""
        with open(config_file, 'r') as f:
            self.user_config = yaml.safe_load(f)
    
    def get(self, key: str, default: Any = None, required: bool = False) -> Any:
        """
        Get a configuration value with priority resolution
        
        Args:
            key: Configuration key
            default: Fallback default (lowest priority)
            required: If True, raise error if not found
        
        Returns:
            Configuration value
            
        Raises:
            ConfigurationError: If required=True and key not found
        """
        # Check for deprecated parameters
        if key in self.deprecated_params:
            replacement = self.deprecated_params[key].get('replacement')
            message = self.deprecated_params[key].get('message', '')
            warning = f"Warning: Parameter '{key}' is deprecated. {message}"
            if replacement:
                warning += f" Use '{replacement}' instead."
            print(warning, file=sys.stderr)
        
        # Priority order
        if key in self.user_config:
            return self.user_config[key]
        
        if key in self.community_overrides:
            return self.community_overrides[key]
        
        if key in self.script_defaults:
            return self.script_defaults[key]
        
        if default is not None:
            return default
        
        # Check if this is a required parameter
        if required or key in self.required_params:
            raise ConfigurationError(
                f"Required parameter '{key}' not found in configuration.\n"
                f"Script: {self.script_name}\n"
                f"Please add '{key}' to your experiment configuration or community defaults."
            )
        
        return None
    
    def require(self, *keys: str):
        """
        Validate that required keys exist, raising clear errors if not
        
        Args:
            *keys: One or more required configuration keys
            
        Raises:
            ConfigurationError: If any required key is missing
        """
        missing = []
        for key in keys:
            if self.get(key) is None:
                missing.append(key)
        
        if missing:
            raise ConfigurationError(
                f"Missing required parameters for {self.script_name}:\n" +
                "\n".join(f"  - {key}" for key in missing) +
                "\n\nThese must be provided in your experiment configuration."
            )
    
    def validate_all_required(self):
        """Validate all parameters marked as required"""
        if self.required_params:
            self.require(*self.required_params)
    
    def get_with_context(self, key: str, default: Any = None) -> tuple[Any, str]:
        """
        Get value and return where it came from (for debugging/logging)
        
        Returns:
            (value, source) where source is 'user', 'community', 'script', or 'default'
        """
        if key in self.user_config:
            return self.user_config[key], 'user'
        if key in self.community_overrides:
            return self.community_overrides[key], 'community'
        if key in self.script_defaults:
            return self.script_defaults[key], 'script'
        return default, 'default'
    
    def summary(self) -> str:
        """Generate a summary of configuration sources"""
        lines = [f"\nConfiguration Summary for {self.script_name}:"]
        
        # Collect all keys
        all_keys = set()
        all_keys.update(self.user_config.keys())
        all_keys.update(self.community_overrides.keys())
        all_keys.update(self.script_defaults.keys())
        all_keys.update(self.required_params)
        
        for key in sorted(all_keys):
            value, source = self.get_with_context(key)
            required_mark = " [REQUIRED]" if key in self.required_params else ""
            lines.append(f"  {key}: {value} (from: {source}){required_mark}")
        
        return "\n".join(lines)


class ExperimentBuilder:
    def __init__(self, config_file: str, base_dir: str = "./experiments"):
        """Initialize experiment builder with configuration"""
        self.config_file = config_file
        self.base_dir = Path(base_dir)
        
        # Initialize script configuration
        self.cfg = ScriptConfig("make_experiment")
        self.cfg.load_script_defaults()
        self.cfg.load_user_config(config_file)
        
        # Load community overrides if specified
        community = self.cfg.get('community')
        if community:
            self.cfg.load_community_overrides(community)
        
        # Validate required parameters up front
        try:
            self.cfg.validate_all_required()
        except ConfigurationError as e:
            print(f"ERROR: {e}", file=sys.stderr)
            sys.exit(1)
        
        # Core parameters
        self.exp_name = self.cfg.get('experiment_name', required=True)
        self.exp_dir = self.base_dir / self.exp_name
        
    def create_experiment_directory(self):
        """Create the experiment directory structure"""
        print(f"Creating experiment directory: {self.exp_dir}")
        
        # Get directory structure from config (with defaults)
        subdirs = self.cfg.get('experiment_subdirs', 
                               ['input', 'output', 'restart', 'scripts', 'logs'])
        
        if self.exp_dir.exists():
            overwrite_policy = self.cfg.get('overwrite_policy', 'prompt')
            
            if overwrite_policy == 'prompt':
                response = input(f"Experiment {self.exp_name} exists. Overwrite? [y/N]: ")
                if response.lower() != 'y':
                    print("Aborting.")
                    sys.exit(1)
            elif overwrite_policy == 'error':
                raise ConfigurationError(
                    f"Experiment {self.exp_name} already exists. "
                    "Set overwrite_policy='allow' or 'prompt' to proceed."
                )
            elif overwrite_policy == 'allow':
                print(f"  Overwriting existing experiment")
            
            shutil.rmtree(self.exp_dir)
        
        # Create structure
        for subdir in subdirs:
            (self.exp_dir / subdir).mkdir(parents=True, exist_ok=True)
        
        print("  ✓ Directory structure created")
    
    def link_boundary_conditions(self):
        """Link boundary condition files based on configuration"""
        print("Linking boundary conditions...")
        
        resolution = self.cfg.get('resolution', required=True)
        input_dir = self.exp_dir / "input"
        
        # Boundary condition base path (can be overridden by community)
        bc_base = Path(self.cfg.get('boundary_condition_base', 
                                    '/discover/nobackup/projects/gmao/esm/boundary_conditions'))
        
        # Grid files
        grid_dir = bc_base / "grid" / resolution
        if grid_dir.exists():
            (input_dir / "grid").symlink_to(grid_dir)
            print(f"  ✓ Linked grid files for {resolution}")
        else:
            # Is this required?
            if self.cfg.get('require_grid_files', True):
                raise ConfigurationError(
                    f"Grid files not found at {grid_dir}. "
                    f"Resolution {resolution} may not be available."
                )
        
        # Ocean-specific boundary conditions
        ocean_component = self.cfg.get('ocean_component')
        if ocean_component and ocean_component != 'none':
            ocean_bc = bc_base / "ocean" / ocean_component.lower()
            if ocean_bc.exists():
                (input_dir / "ocean_bc").symlink_to(ocean_bc)
                print(f"  ✓ Linked {ocean_component} boundary conditions")
    
    def build(self, verbose: bool = False):
        """Execute full experiment setup"""
        print("=" * 60)
        print(f"Building Experiment: {self.exp_name}")
        print("=" * 60)
        
        if verbose:
            print(self.cfg.summary())
        
        self.create_experiment_directory()
        self.link_boundary_conditions()
        # ... other steps ...
        
        print("\n" + "=" * 60)
        print("Experiment setup complete!")
        print(f"Directory: {self.exp_dir}")
        print("=" * 60)
```

## Script Default Files

### Script Defaults (Maintained by Script Authors)

```yaml
# make_experiment.defaults.yaml
# Default configuration for make_experiment.py script
# Maintained by the core scripting team

version: 1.0

# Required parameters - must be provided by user or community
required:
  - experiment_name
  - resolution

# Optional parameters with defaults
defaults:
  # Directory structure
  experiment_subdirs:
    - input
    - output
    - restart
    - scripts
    - logs
    - plots
  
  # Boundary conditions
  boundary_condition_base: /discover/nobackup/projects/gmao/esm/boundary_conditions
  require_grid_files: true
  
  # Behavior
  overwrite_policy: prompt  # prompt, allow, error
  
  # Linking behavior
  link_type: symlink  # symlink, copy, hardlink
  verify_links: true
  
  # Output
  verbose: false
  log_file: null  # null = no log file

# Deprecated parameters (for smooth migration)
deprecated:
  exp_dir:
    replacement: experiment_name
    message: "Use experiment_name instead. exp_dir is computed automatically."
    removed_in_version: "2.0"
```

### Community Overrides

```yaml
# communities/climate/script_overrides/make_experiment.yaml
# Climate community's customizations for make_experiment.py

# Override specific defaults
boundary_condition_base: /discover/nobackup/projects/gmao/climate_bc

# Add additional subdirectories specific to climate work
experiment_subdirs:
  - input
  - output
  - restart
  - scripts
  - logs
  - plots
  - diagnostics
  - regrid_cache

# Climate community prefers errors over prompts in batch workflows
overwrite_policy: error

# Always create detailed logs
verbose: true
log_file: "{experiment_name}_setup.log"
```

### Weather Community Overrides

```yaml
# communities/weather/script_overrides/make_experiment.yaml
# Weather community's customizations

boundary_condition_base: /discover/nobackup/projects/gmao/weather_bc

# Weather runs need fewer directories
experiment_subdirs:
  - input
  - output
  - restart
  - scripts

# Weather allows overwrites (rapid iteration)
overwrite_policy: allow

# Different linking strategy for weather
link_type: copy  # They prefer copies for faster I/O
```

## Handling New Parameters Without Defaults

Here's a strategy for parameters that **cannot have a reasonable default**:

```python
# make_experiment.defaults.yaml (version 1.5)
version: 1.5

# NEW REQUIRED PARAMETER in v1.5
required:
  - experiment_name
  - resolution
  - output_frequency  # NEW: must be specified

# Parameters that need attention in this version
migration_notes:
  v1.5:
    - parameter: output_frequency
      added: true
      message: |
        New required parameter 'output_frequency' must be specified.
        Valid values: 'hourly', '6hourly', 'daily', 'monthly'
        This replaces the previous hardcoded daily output.
      
    - parameter: boundary_condition_base
      changed: true
      message: |
        Default path changed from /gpfsm/... to /discover/nobackup/...
        If using old path, specify explicitly in your configuration.
```

```python
# Enhanced error handling in script

class ScriptConfig:
    # ... previous methods ...
    
    def check_version_compatibility(self, user_version: Optional[str] = None):
        """
        Check if user's config is compatible with current script version
        Show migration notes if needed
        """
        script_version = self.script_defaults.get('version', '1.0')
        
        if user_version and self._version_less_than(user_version, script_version):
            # User config is from older version
            self._show_migration_notes(user_version, script_version)
    
    def _show_migration_notes(self, from_version: str, to_version: str):
        """Show migration notes for version upgrade"""
        notes = self.script_defaults.get('migration_notes', {})
        
        print("\n" + "!" * 60)
        print(f"Configuration Migration Required")
        print(f"Your config version: {from_version}")
        print(f"Script version: {to_version}")
        print("!" * 60)
        
        # Show relevant notes
        for version, changes in notes.items():
            if self._version_less_than(from_version, version):
                print(f"\nChanges in {version}:")
                for change in changes:
                    print(f"\n  Parameter: {change['parameter']}")
                    if change.get('added'):
                        print(f"    STATUS: NEWLY REQUIRED")
                    elif change.get('changed'):
                        print(f"    STATUS: CHANGED")
                    print(f"    {change['message']}")
        
        print("\n" + "!" * 60 + "\n")
    
    def get(self, key: str, default: Any = None, required: bool = False, 
            help_message: Optional[str] = None) -> Any:
        """
        Enhanced get with better error messages
        
        Args:
            key: Configuration key
            default: Fallback default
            required: If True, raise error if not found
            help_message: Custom help message for this parameter
        """
        # ... previous logic ...
        
        if required or key in self.required_params:
            error_msg = f"Required parameter '{key}' not found in configuration."
            
            if help_message:
                error_msg += f"\n\n{help_message}"
            else:
                # Try to find help from defaults file
                param_docs = self.script_defaults.get('parameter_docs', {})
                if key in param_docs:
                    error_msg += f"\n\n{param_docs[key]}"
            
            error_msg += (
                f"\n\nScript: {self.script_name}"
                f"\n\nTo fix this, add the following to your configuration:"
                f"\n  {key}: <value>"
            )
            
            # Show example values if available
            examples = self.script_defaults.get('examples', {})
            if key in examples:
                error_msg += f"\n\nExample values:"
                for example in examples[key]:
                    error_msg += f"\n  - {example}"
            
            raise ConfigurationError(error_msg)
        
        return None
```

### Enhanced Default File with Documentation

```yaml
# make_experiment.defaults.yaml (version 2.0)
version: 2.0

required:
  - experiment_name
  - resolution
  - output_frequency

defaults:
  experiment_subdirs:
    - input
    - output
    - restart
    - scripts
    - logs
  overwrite_policy: prompt
  boundary_condition_base: /discover/nobackup/projects/gmao/esm/boundary_conditions

# Documentation for parameters (used in error messages)
parameter_docs:
  experiment_name: |
    Unique name for this experiment.
    Used as directory name and job name.
    Must contain only alphanumeric characters, hyphens, and underscores.
  
  output_frequency: |
    How often to write model output.
    Valid values: hourly, 3hourly, 6hourly, daily, monthly
    Higher frequency = more data but slower I/O.
  
  resolution: |
    Model horizontal resolution.
    Available: C48, C96, C192, C384, C768
    Higher resolution = more accurate but much slower.

# Example values (shown in error messages)
examples:
  experiment_name:
    - "test_run_001"
    - "climate_rcp85_highres"
    - "weather_forecast_20260110"
  
  output_frequency:
    - "daily"
    - "6hourly"
    - "monthly"
  
  resolution:
    - "C96"  # recommended for testing
    - "C192"  # production climate runs

# Migration guidance
migration_notes:
  v2.0:
    - parameter: output_frequency
      added: true
      message: |
        BREAKING CHANGE: 'output_frequency' is now required.
        
        Previous behavior: Output was written daily by default.
        New behavior: You must explicitly specify output frequency.
        
        For existing experiments, add this to your config:
          output_frequency: daily
        
        This change allows better control over output and improves
        performance for high-frequency output scenarios.
```

## Usage Pattern

### User runs script with new required parameter missing:

```bash
$ python make_experiment.py my_old_config.yaml

ERROR: Required parameter 'output_frequency' not found in configuration.

How often to write model output.
Valid values: hourly, 3hourly, 6hourly, daily, monthly
Higher frequency = more data but slower I/O.

Script: make_experiment

To fix this, add the following to your configuration:
  output_frequency: <value>

Example values:
  - daily
  - 6hourly
  - monthly
```

### Community provides the default:

```yaml
# communities/climate/script_overrides/make_experiment.yaml

# Climate community standard output frequency
output_frequency: monthly
```

Now climate users don't need to specify it individually!

## Best Practices Summary

1. **Script defaults file**: Maintained by script authors
   - Document all parameters
   - Provide examples
   - Include migration notes

2. **Required vs optional**: 
   - Required: No reasonable default, user must decide
   - Optional with default: Reasonable default exists
   - Optional without default: Truly optional

3. **Community overrides**: 
   - Can provide values for required parameters
   - Establishes "community standard practice"
   - Users can still override

4. **New parameters**:
   - Add to `required` list if no good default
   - Provide clear error messages with examples
   - Document in migration_notes
   - Consider if community should provide default

5. **Version compatibility**:
   - Track versions in config files
   - Check compatibility at runtime
   - Show migration guidance automatically

## What do you think?

Key questions:
1. **Should communities be allowed to turn required params into optional** by providing defaults?
2. **Validation**: Should script defaults include validation rules (min/max, regex, etc.)?
3. **Discovery**: How do users learn what parameters are available without reading source code?


**User**
Does some form of templating (e.g., by python string interpolation) make sense as part of this process?     Or is that a bad idea?

Related question.  If after experiment creation, the scientist wants to change anything (via the yaml config files), it would seem that a private copy of the "final" configs should be copied into the experiment directory.   This seems safe for model component configurations (and is existing practice), but for the other scripts, maybe it is best to always refer back to the model installation directory?


**ChatGSFC**
Excellent questions! Both touch on important design decisions about mutability and reproducibility.

## Templating: Yes, with Discipline

Templating makes a lot of sense, but you need to be careful about **when** and **where** it happens. Here's my thinking:

### Good Use Cases for Templating:

```python
# config_template.py

import yaml
import re
from pathlib import Path
from typing import Dict, Any
from string import Template

class ConfigTemplate:
    """
    Handle templating in configuration files
    
    Supports:
    - Simple substitution: ${experiment_name}
    - Computed values: ${resolution.lower()}
    - Path composition: ${base_dir}/${experiment_name}/output
    - References to other config values: ${project_account}
    """
    
    def __init__(self, config: Dict[str, Any], context: Dict[str, Any] = None):
        """
        Args:
            config: The configuration dictionary
            context: Additional context for templates (e.g., paths, environment)
        """
        self.config = config
        self.context = context or {}
        self._resolved = {}
        
    def resolve(self) -> Dict[str, Any]:
        """Resolve all template strings in configuration"""
        return self._resolve_dict(self.config)
    
    def _resolve_dict(self, d: Dict) -> Dict:
        """Recursively resolve a dictionary"""
        resolved = {}
        for key, value in d.items():
            if isinstance(value, dict):
                resolved[key] = self._resolve_dict(value)
            elif isinstance(value, list):
                resolved[key] = [self._resolve_value(item) for item in value]
            else:
                resolved[key] = self._resolve_value(value)
        return resolved
    
    def _resolve_value(self, value: Any) -> Any:
        """Resolve a single value"""
        if not isinstance(value, str):
            return value
        
        # Skip if no template markers
        if '${' not in value:
            return value
        
        # Build template context
        template_context = {
            **self.context,
            **self.config,
            **self._resolved
        }
        
        # Use Python's Template for safe substitution
        try:
            template = Template(value)
            return template.safe_substitute(template_context)
        except Exception as e:
            print(f"Warning: Could not resolve template '{value}': {e}")
            return value


class ExperimentConfig:
    """Enhanced configuration with templating support"""
    
    def __init__(self, wizard_config_file: str):
        """Load wizard output and prepare for experiment creation"""
        with open(wizard_config_file, 'r') as f:
            self.raw_config = yaml.safe_load(f)
        
        # Add computed context
        self.context = self._build_context()
        
        # Resolve templates
        templater = ConfigTemplate(self.raw_config, self.context)
        self.config = templater.resolve()
    
    def _build_context(self) -> Dict[str, Any]:
        """Build additional context for templates"""
        import os
        from datetime import datetime
        
        context = {
            # Environment
            'USER': os.environ.get('USER', 'unknown'),
            'HOME': os.environ.get('HOME'),
            'HOSTNAME': os.environ.get('HOSTNAME', 'unknown'),
            
            # Timestamps
            'timestamp': datetime.now().strftime('%Y%m%d_%H%M%S'),
            'date': datetime.now().strftime('%Y%m%d'),
            'year': datetime.now().strftime('%Y'),
            
            # System paths (from installation)
            'model_root': os.environ.get('MODEL_ROOT', '/discover/nobackup/projects/gmao/esm'),
            'scratch_root': os.environ.get('NOBACKUP', '/discover/nobackup'),
        }
        
        return context
```

### Example Templated Configuration:

```yaml
# User's wizard output (experiment_config.yaml)
experiment_name: climate_test_001
resolution: C96
ocean_component: MOM6
project_account: s1234

# These use templating - resolved at experiment creation time
experiment_root: ${scratch_root}/${USER}/experiments
archive_root: /archive/u/${USER}/experiments
job_name: ${experiment_name}_${resolution}

# Component-specific configs can reference other values
mom6_config:
  dt_ocean: 3600
  layout: ${resolution}_layout  # References resolution
  
# Output paths with templating
output_paths:
  history: ${experiment_root}/${experiment_name}/output
  restart: ${experiment_root}/${experiment_name}/restart
  plots: ${experiment_root}/${experiment_name}/plots/${date}
  
# Job submission
batch_config:
  account: ${project_account}
  job_name: ${experiment_name}
  output_log: ${experiment_root}/${experiment_name}/logs/${job_name}_%j.out
```

### When Templates Are Resolved:

```python
#!/usr/bin/env python3
# make_experiment.py

class ExperimentBuilder:
    def __init__(self, config_file: str):
        # Load and resolve templates ONCE at experiment creation time
        self.exp_config = ExperimentConfig(config_file)
        self.config = self.exp_config.config
        
        self.exp_name = self.config['experiment_name']
        self.exp_dir = Path(self.config['experiment_root']) / self.exp_name
        
    def save_resolved_config(self):
        """
        Save the FULLY RESOLVED config to experiment directory
        
        This is important: the saved config has NO templates.
        It's a snapshot of exactly what was used.
        """
        resolved_config_path = self.exp_dir / "experiment_config.yaml"
        
        with open(resolved_config_path, 'w') as f:
            # Add metadata
            config_with_metadata = {
                '_metadata': {
                    'created_from': str(Path(self.config_file).absolute()),
                    'created_at': datetime.now().isoformat(),
                    'created_by': os.environ.get('USER'),
                    'script_version': '1.0',
                    'model_version': self._get_model_version(),
                },
                **self.config
            }
            yaml.dump(config_with_metadata, f, default_flow_style=False)
        
        print(f"  ✓ Resolved configuration saved: {resolved_config_path}")
```

### Templating is Bad For:

❌ **Component model configurations** - These should be explicit, no magic
❌ **Runtime decisions** - Don't evaluate at model runtime
❌ **Complex logic** - Keep it simple, no conditionals in YAML

## Configuration Files: Installation vs Experiment

This is a critical architectural decision. Here's my recommendation:

### Two-Phase Configuration Strategy

```
Phase 1: Experiment Creation (make_experiment.py)
  Input:  wizard config (templates, high-level)
  Output: experiment directory with resolved configs

Phase 2: Experiment Execution (run scripts in experiment dir)
  Input:  experiment directory configs (no templates, explicit)
  Output: model run, results
```

### What Gets Copied vs Referenced:

```python
#!/usr/bin/env python3
# make_experiment.py

class ExperimentBuilder:
    
    def generate_component_configs(self):
        """
        Generate/copy configuration files for model components
        
        Strategy:
        - Component configs: COPY and customize (user will modify)
        - Script implementations: REFERENCE install location (don't copy)
        - Script configs: COPY script-specific settings only
        """
        print("Generating component configuration files...")
        
        config_dir = self.exp_dir / "config"
        config_dir.mkdir(exist_ok=True)
        
        # 1. Copy component default configs and customize them
        self._generate_model_configs(config_dir)
        
        # 2. Create experiment-specific script config (NOT the scripts themselves)
        self._generate_script_config(config_dir)
        
        # 3. Create wrapper scripts that reference installation
        self._generate_wrapper_scripts()
        
        print("  ✓ Component configurations generated")
    
    def _generate_model_configs(self, config_dir: Path):
        """
        Copy and customize component configs
        
        These are COPIED because:
        - Users frequently modify them
        - Each experiment needs different settings
        - Must be preserved for reproducibility
        """
        # Get component defaults
        mom6_defaults = self._load_component_defaults('mom6')
        
        # Customize based on user config
        mom6_config = {
            **mom6_defaults,
            'dt_ocean': self.config.get('mom6_timestep', mom6_defaults['dt_ocean']),
            'nk': self.config.get('mom6_vertical_levels', mom6_defaults['nk']),
        }
        
        # Write to experiment directory
        with open(config_dir / "MOM_input", 'w') as f:
            self._write_mom6_namelist(f, mom6_config)
        
        print(f"  ✓ Copied and customized MOM6 config to {config_dir}")
    
    def _generate_script_config(self, config_dir: Path):
        """
        Create experiment-specific script configuration
        
        This contains ONLY the configuration, not the script logic.
        Scripts themselves remain in installation directory.
        """
        script_config = {
            'experiment_name': self.exp_name,
            'experiment_dir': str(self.exp_dir),
            'model_root': self.config['model_root'],
            'script_version': '1.0',
            
            # Script-specific settings extracted from main config
            'archive_settings': {
                'destination': self.config.get('archive_root'),
                'compress': self.config.get('compress_output', True),
                'cleanup_after': self.config.get('cleanup_after_archive', False),
            },
            
            'postprocess_settings': {
                'plot_types': self.config.get('plot_types', ['timeseries', 'maps']),
                'variables': self.config.get('variables_to_plot', ['SST', 'SSS']),
            }
        }
        
        with open(config_dir / "script_config.yaml", 'w') as f:
            yaml.dump(script_config, f)
        
        print(f"  ✓ Generated script configuration")
    
    def _generate_wrapper_scripts(self):
        """
        Create wrapper scripts that call installation scripts
        
        These wrappers:
        - Live in experiment directory
        - Are simple and rarely need editing
        - Call the real scripts from installation
        - Pass experiment-specific config
        """
        scripts_dir = self.exp_dir / "scripts"
        model_root = Path(self.config['model_root'])
        
        # Archive wrapper
        archive_wrapper = scripts_dir / "archive_results.sh"
        with open(archive_wrapper, 'w') as f:
            f.write(f"""#!/bin/bash
# Wrapper script - calls installation script with experiment config

set -e

EXPERIMENT_DIR="{self.exp_dir}"
MODEL_ROOT="{model_root}"
SCRIPT_CONFIG="$EXPERIMENT_DIR/config/script_config.yaml"

# Call the actual script from installation
python3 "$MODEL_ROOT/scripts/archive_results.py" \\
    --experiment-dir "$EXPERIMENT_DIR" \\
    --config "$SCRIPT_CONFIG" \\
    "$@"
""")
        archive_wrapper.chmod(0o755)
        
        # Postprocess wrapper
        postprocess_wrapper = scripts_dir / "postprocess.sh"
        with open(postprocess_wrapper, 'w') as f:
            f.write(f"""#!/bin/bash
# Wrapper script - calls installation script with experiment config

set -e

EXPERIMENT_DIR="{self.exp_dir}"
MODEL_ROOT="{model_root}"
SCRIPT_CONFIG="$EXPERIMENT_DIR/config/script_config.yaml"

# Call the actual script from installation
python3 "$MODEL_ROOT/scripts/postprocess.py" \\
    --experiment-dir "$EXPERIMENT_DIR" \\
    --config "$SCRIPT_CONFIG" \\
    "$@"
""")
        postprocess_wrapper.chmod(0o755)
        
        print(f"  ✓ Generated wrapper scripts")
```

### Experiment Directory Structure:

```
experiment_001/
├── config/
│   ├── experiment_config.yaml    # COPIED - fully resolved wizard output
│   ├── script_config.yaml        # COPIED - script-specific settings
│   ├── MOM_input                 # COPIED - user will modify
│   ├── AGCM.rc                   # COPIED - user will modify
│   └── CAP.rc                    # COPIED - user will modify
│
├── scripts/
│   ├── archive_results.sh        # WRAPPER - calls installation script
│   ├── postprocess.sh            # WRAPPER - calls installation script
│   └── run_model.sh              # CUSTOM - batch submission (user may edit)
│
├── input/                         # Symlinks to boundary conditions
├── output/                        # Model output
├── restart/                       # Restart files
└── logs/                          # Job logs
```

### The Real Scripts Stay in Installation:

```
/discover/nobackup/projects/gmao/esm/v2.5/
├── scripts/
│   ├── archive_results.py        # INSTALLATION - don't copy
│   ├── postprocess.py            # INSTALLATION - don't copy
│   ├── make_experiment.py        # INSTALLATION - don't copy
│   └── wizard.py                 # INSTALLATION - don't copy
│
├── script_defaults/
│   ├── archive_results.defaults.yaml
│   ├── postprocess.defaults.yaml
│   └── ...
│
└── component_defaults/
    ├── mom6_defaults.yaml
    └── ...
```

### How Scripts Load Configuration:

```python
#!/usr/bin/env python3
# archive_results.py (in installation directory)

import argparse
from pathlib import Path

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('--experiment-dir', required=True,
                       help='Experiment directory')
    parser.add_argument('--config', 
                       help='Script config file (default: <exp_dir>/config/script_config.yaml)')
    args = parser.parse_args()
    
    exp_dir = Path(args.experiment_dir)
    
    # Load script config from experiment directory
    if args.config:
        script_config_file = args.config
    else:
        script_config_file = exp_dir / "config" / "script_config.yaml"
    
    # Load script defaults from installation
    script_root = Path(__file__).parent.parent
    cfg = ScriptConfig("archive_results")
    cfg.load_script_defaults(script_root / "script_defaults" / "archive_results.defaults.yaml")
    cfg.load_user_config(script_config_file)
    
    # Do the work...
    archive_results(cfg, exp_dir)
```

## Benefits of This Approach:

### ✅ Reproducibility
- Experiment config is fully resolved and frozen
- Component configs are copied (visible, modifiable)
- Script version is recorded in metadata

### ✅ Upgradability
- Script bugs can be fixed in installation
- Users get fixes without changing experiments
- Wrapper scripts rarely need modification

### ✅ Customization
- Users can edit component configs in experiment dir
- Users can edit wrapper scripts if needed (rare)
- Script configs can be modified

### ✅ Maintenance
- Core script logic maintained in one place
- Don't have to update N experiments when fixing script bugs
- Can deprecate parameters cleanly

## When Users Want to Modify:

```bash
# Scientist wants to change output frequency after experiment creation

# BAD: Edit the wizard config and re-run make_experiment
#      (loses any manual changes, could mismatch model version)

# GOOD Option 1: Edit the component config directly
cd experiment_001/config
vi MOM_input  # Change output frequency
cd ../scripts
sbatch run_model.sh

# GOOD Option 2: Edit script config if it's a script parameter
cd experiment_001/config
vi script_config.yaml  # Change archive settings
cd ../scripts
./archive_results.sh

# GOOD Option 3: Re-run wizard with --base-config for NEW experiment
python3 /path/to/wizard.py \
    --base-config experiment_001/config/experiment_config.yaml \
    --output experiment_002_config.yaml
# (modify what you want in wizard)
python3 /path/to/make_experiment.py experiment_002_config.yaml
```

## Edge Case: User Wants to Modify Script Logic

```bash
# User thinks postprocess.py has a bug or wants custom behavior

# Option 1: Fix in installation (if it's really a bug)
cd /discover/nobackup/projects/gmao/esm/v2.5/scripts
# (make fix, all users benefit)

# Option 2: Local override in experiment
cd experiment_001/scripts
cp /discover/.../postprocess.py ./postprocess_custom.py
# Edit wrapper to call local copy
vi postprocess.sh
# Change: python3 "$MODEL_ROOT/scripts/postprocess.py"
# To:     python3 "./postprocess_custom.py"
```

## Summary

**Templating**: Yes, but only in wizard → experiment creation phase
- Resolved ONCE when experiment is created
- Saved in resolved form (no templates in experiment dir)
- Provides flexibility without runtime complexity

**Configuration Files**:
- **Component configs**: COPY to experiment (users modify these)
- **Script configs**: COPY settings only (not script code)
- **Script implementations**: REFERENCE installation (stay in one place)
- **Wrapper scripts**: GENERATE thin wrappers in experiment

This gives you:
- Reproducibility (everything explicit in experiment dir)
- Maintainability (scripts in one place)
- Flexibility (users can override if needed)

What do you think? Does this match your mental model?


**User**
I want to consider a concrete use case.  E.g., suppose the config file for MOM has parameters NX and NY for ocean grid resolution.

A prompt in the ocean questions could ask the user to choose a specific choice of resolution from a small set of validated/supported resolutions.   Presumably those selected values of NX and NY appear in the ocean config file in the experiment directory when it is set up.   How is that "edit" to the config file accomplished?


**ChatGSFC**
Great concrete example! This is where the "configuration generation" meets "templating" meets "component defaults". Let me work through several approaches:

## Approach 1: Direct Value Mapping (Simplest)

The wizard question stores the computed values directly:

```yaml
# questions/mom6_questions.yaml
questions:
  - id: mom6_grid_choice
    prompt: "Select MOM6 ocean grid resolution"
    type: choice
    required: true
    options:
      - value: "025deg"
        label: "1/4 degree (1440x1080) - Standard climate"
        parameters:
          NX: 1440
          NY: 1080
          DT: 3600
      - value: "050deg"
        label: "1/2 degree (720x540) - Fast testing"
        parameters:
          NX: 720
          NY: 540
          DT: 7200
      - value: "010deg"
        label: "1/10 degree (3600x2700) - Eddy resolving"
        parameters:
          NX: 3600
          NY: 2700
          DT: 900
```

When the user selects an option, the wizard "flattens" the parameters:

```python
# wizard.py

def ask_question(self, question: Dict, component: Optional[str] = None) -> Any:
    # ... existing code ...
    
    if qtype == 'choice':
        # ... get answer from questionary ...
        
        # Check if this choice has associated parameters
        for opt in question['options']:
            if opt['value'] == answer:
                # Store the main answer
                self.answers[qid] = answer
                
                # Also store any associated parameters
                if 'parameters' in opt:
                    for param_key, param_value in opt['parameters'].items():
                        # Prefix with component or question id to avoid collisions
                        full_key = f"mom6_{param_key}" if component == 'mom6' else f"{qid}_{param_key}"
                        self.answers[full_key] = param_value
                        print(f"    Setting {param_key} = {param_value}")
                
                break
    
    return answer
```

Now the wizard output has:

```yaml
# experiment_config.yaml (wizard output)
mom6_grid_choice: "025deg"
mom6_NX: 1440
mom6_NY: 1080
mom6_DT: 3600
```

Then in `make_experiment.py`:

```python
def _generate_mom6_config(self, config_dir: Path):
    """Generate MOM6 configuration from wizard choices"""
    
    # Load the MOM6 default/template config
    mom6_template = self._load_component_template('mom6', 'MOM_input')
    
    # Apply user selections
    mom6_config = {
        **mom6_template,
        'NX': self.config.get('mom6_NX', required=True),
        'NY': self.config.get('mom6_NY', required=True),
        'DT_OCEAN': self.config.get('mom6_DT', 3600),
    }
    
    # Write as MOM6 namelist format
    self._write_mom6_namelist(config_dir / "MOM_input", mom6_config)
```

## Approach 2: Lookup Table (More Maintainable)

Keep the complex parameter sets separate from questions:

```yaml
# component_defaults/mom6_grid_catalog.yaml
# Maintained by MOM6 experts
grids:
  "025deg":
    name: "1/4 degree global"
    NX: 1440
    NY: 1080
    NX_HALO: 4
    NY_HALO: 4
    DT_OCEAN: 3600
    NIGLOBAL: 1440
    NJGLOBAL: 1080
    layout: [48, 36]  # MPI layout
    boundary_condition_dir: "mom6_grids/025deg"
    description: "Standard resolution for climate runs"
    
  "050deg":
    name: "1/2 degree global"
    NX: 720
    NY: 540
    NX_HALO: 4
    NY_HALO: 4
    DT_OCEAN: 7200
    NIGLOBAL: 720
    NJGLOBAL: 540
    layout: [24, 18]
    boundary_condition_dir: "mom6_grids/050deg"
    description: "Fast testing and development"
    
  "010deg":
    name: "1/10 degree global"
    NX: 3600
    NY: 2700
    NX_HALO: 4
    NY_HALO: 4
    DT_OCEAN: 900
    NIGLOBAL: 3600
    NJGLOBAL: 2700
    layout: [120, 90]
    boundary_condition_dir: "mom6_grids/010deg"
    description: "Eddy-resolving, very expensive"
```

Simplified question file:

```yaml
# questions/mom6_questions.yaml
questions:
  - id: mom6_grid_choice
    prompt: "Select MOM6 ocean grid resolution"
    type: choice
    required: true
    catalog: "mom6_grid_catalog.yaml"  # Reference to catalog
    catalog_key: "grids"
```

Wizard dynamically loads choices from catalog:

```python
# wizard.py

def ask_question(self, question: Dict, component: Optional[str] = None) -> Any:
    qid = question['id']
    qtype = question['type']
    
    if qtype == 'choice':
        # Check if choices come from a catalog
        if 'catalog' in question:
            choices = self._load_choices_from_catalog(
                question['catalog'],
                question.get('catalog_key')
            )
        else:
            # Use inline options
            choices = self._build_choices(question['options'])
        
        answer = questionary.select(
            question['prompt'],
            choices=choices
        ).ask()
        
        return answer

def _load_choices_from_catalog(self, catalog_file: str, catalog_key: str) -> List:
    """Load choice options from a catalog file"""
    catalog_path = Path("component_defaults") / catalog_file
    
    with open(catalog_path, 'r') as f:
        catalog = yaml.safe_load(f)
    
    # Navigate to the right key
    choices_data = catalog
    if catalog_key:
        for key in catalog_key.split('.'):
            choices_data = choices_data[key]
    
    # Build questionary choices
    choices = []
    for choice_id, choice_data in choices_data.items():
        label = f"{choice_data['name']}"
        if 'description' in choice_data:
            label += f" - {choice_data['description']}"
        
        choices.append(questionary.Choice(
            title=label,
            value=choice_id
        ))
    
    return choices
```

Wizard output is just the choice ID:

```yaml
# experiment_config.yaml (wizard output)
mom6_grid_choice: "025deg"
```

Then `make_experiment.py` looks up all the parameters:

```python
class ComponentConfigGenerator:
    """Handles generation of component configuration files"""
    
    def __init__(self, model_root: Path):
        self.model_root = model_root
        self.component_defaults_dir = model_root / "component_defaults"
        self.catalogs = {}
    
    def load_catalog(self, catalog_name: str) -> Dict:
        """Load a component parameter catalog"""
        if catalog_name not in self.catalogs:
            catalog_path = self.component_defaults_dir / catalog_name
            with open(catalog_path, 'r') as f:
                self.catalogs[catalog_name] = yaml.safe_load(f)
        return self.catalogs[catalog_name]
    
    def get_grid_parameters(self, component: str, grid_choice: str) -> Dict:
        """Look up grid parameters from catalog"""
        catalog = self.load_catalog(f"{component}_grid_catalog.yaml")
        
        if grid_choice not in catalog['grids']:
            raise ConfigurationError(
                f"Unknown grid choice '{grid_choice}' for {component}. "
                f"Valid choices: {list(catalog['grids'].keys())}"
            )
        
        return catalog['grids'][grid_choice]


class ExperimentBuilder:
    def __init__(self, config_file: str):
        # ... existing init ...
        self.component_generator = ComponentConfigGenerator(
            Path(self.config['model_root'])
        )
    
    def _generate_mom6_config(self, config_dir: Path):
        """Generate MOM6 configuration from wizard choices"""
        
        # Get the user's grid choice
        grid_choice = self.config.get('mom6_grid_choice', required=True)
        
        # Look up all parameters for this grid
        grid_params = self.component_generator.get_grid_parameters('mom6', grid_choice)
        
        print(f"  Using MOM6 grid: {grid_params['name']}")
        print(f"    Resolution: {grid_params['NX']} x {grid_params['NY']}")
        print(f"    Timestep: {grid_params['DT_OCEAN']}s")
        
        # Load the base MOM6 configuration template
        mom6_template = self._load_mom6_template()
        
        # Merge: template defaults + grid-specific params + any user overrides
        mom6_config = {
            **mom6_template,
            **grid_params,
            # User can still override individual parameters if they answered specific questions
            'DT_OCEAN': self.config.get('mom6_timestep', grid_params['DT_OCEAN']),
        }
        
        # Write the configuration file
        self._write_mom6_input(config_dir / "MOM_input", mom6_config)
        
        # Also store the grid metadata for scripts
        with open(config_dir / "mom6_grid_metadata.yaml", 'w') as f:
            yaml.dump({
                'grid_choice': grid_choice,
                'grid_name': grid_params['name'],
                'parameters': grid_params
            }, f)
```

## Approach 3: Template Files with Substitution (Most Flexible)

Use actual MOM6 input files as templates:

```
# component_defaults/mom6/templates/MOM_input.025deg
! MOM6 Input Configuration - 1/4 degree resolution
! This is a template that will be processed during experiment setup

! Grid dimensions
NX = 1440
NY = 1080
NX_HALO = 4
NY_HALO = 4
NIGLOBAL = 1440
NJGLOBAL = 1080

! Time stepping
DT_OCEAN = 3600  ! Can be overridden by user

! Layout
LAYOUT = 48, 36
IO_LAYOUT = 1, 1

! Physics (these can be templated too)
THICKNESSDIFFUSE = True
THICKNESSDIFFUSE_FIRST = True
```

Or use YAML format with explicit placeholders:

```yaml
# component_defaults/mom6/templates/MOM_input.template.yaml
# MOM6 configuration template
# Placeholders will be substituted during experiment creation

grid:
  # These come from grid choice
  NX: ${NX}
  NY: ${NY}
  NX_HALO: ${NX_HALO}
  NY_HALO: ${NY_HALO}
  NIGLOBAL: ${NIGLOBAL}
  NJGLOBAL: ${NJGLOBAL}
  LAYOUT: ${LAYOUT}

timestep:
  DT_OCEAN: ${DT_OCEAN}  # From grid choice, can be overridden
  
physics:
  THICKNESSDIFFUSE: true
  THICKNESSDIFFUSE_FIRST: true
  # User choices
  DIABATIC_FIRST: ${mom6_diabatic_first}
```

Then generate the config:

```python
def _generate_mom6_config(self, config_dir: Path):
    """Generate MOM6 configuration using templates"""
    
    # Get grid parameters
    grid_choice = self.config.get('mom6_grid_choice', required=True)
    grid_params = self.component_generator.get_grid_parameters('mom6', grid_choice)
    
    # Load template
    template_path = (self.component_defaults_dir / 
                    "mom6" / "templates" / "MOM_input.template.yaml")
    
    with open(template_path, 'r') as f:
        template_content = f.read()
    
    # Build substitution context
    template_context = {
        **grid_params,  # All grid-specific parameters
        **{k: v for k, v in self.config.items() if k.startswith('mom6_')},  # User choices
    }
    
    # Substitute
    from string import Template
    template = Template(template_content)
    resolved_content = template.safe_substitute(template_context)
    
    # Parse and write
    resolved_config = yaml.safe_load(resolved_content)
    
    # Convert to MOM6's actual input format (Fortran namelist)
    self._write_mom6_namelist(config_dir / "MOM_input", resolved_config)
```

## My Recommendation: **Approach 2 (Lookup Table)**

Here's why:

### ✅ Advantages:
1. **Separation of concerns**: Questions vs parameter sets
2. **Maintainability**: MOM6 experts maintain the catalog
3. **Validation**: All validated configurations in one place
4. **Discoverability**: Easy to see what grids are available
5. **Extensibility**: Add new grids without changing question files
6. **Less duplication**: Parameters defined once

### Implementation Details:

```python
# make_experiment.py - Complete MOM6 config generation

def _write_mom6_namelist(self, output_file: Path, config: Dict):
    """
    Write MOM6 configuration in its native format
    
    MOM6 uses a Fortran namelist-like format
    """
    with open(output_file, 'w') as f:
        f.write("! MOM6 Input Configuration\n")
        f.write(f"! Generated by make_experiment.py\n")
        f.write(f"! Grid: {config.get('name', 'unknown')}\n")
        f.write("!\n")
        f.write("\n")
        
        # Grid section
        f.write("! === Grid Configuration ===\n")
        f.write(f"NX = {config['NX']}\n")
        f.write(f"NY = {config['NY']}\n")
        f.write(f"NX_HALO = {config.get('NX_HALO', 4)}\n")
        f.write(f"NY_HALO = {config.get('NY_HALO', 4)}\n")
        f.write(f"NIGLOBAL = {config['NIGLOBAL']}\n")
        f.write(f"NJGLOBAL = {config['NJGLOBAL']}\n")
        
        # Layout
        layout = config.get('layout', [1, 1])
        f.write(f"LAYOUT = {layout[0]}, {layout[1]}\n")
        f.write("\n")
        
        # Timestep
        f.write("! === Time Stepping ===\n")
        f.write(f"DT_OCEAN = {config['DT_OCEAN']}\n")
        f.write("\n")
        
        # Physics (from template or defaults)
        f.write("! === Physics ===\n")
        physics_params = config.get('physics', {})
        for key, value in physics_params.items():
            if isinstance(value, bool):
                f.write(f"{key} = {str(value).upper()}\n")
            else:
                f.write(f"{key} = {value}\n")

def _load_mom6_template(self) -> Dict:
    """Load base MOM6 configuration template"""
    template_file = (self.model_root / "component_defaults" / 
                     "mom6" / "MOM_base_config.yaml")
    
    with open(template_file, 'r') as f:
        return yaml.safe_load(f)

def _generate_mom6_config(self, config_dir: Path):
    """Complete MOM6 configuration generation"""
    
    # 1. Get grid choice and parameters
    grid_choice = self.cfg.get('mom6_grid_choice', required=True)
    grid_params = self.component_generator.get_grid_parameters('mom6', grid_choice)
    
    # 2. Load base template (physics defaults, etc)
    base_config = self._load_mom6_template()
    
    # 3. Merge in priority order:
    #    base template < grid-specific < user overrides
    mom6_config = {
        **base_config,
        **grid_params,
    }
    
    # 4. Apply any user-specified overrides
    # User might have answered additional questions
    user_overrides = {
        'DT_OCEAN': self.cfg.get('mom6_timestep'),  # None if not specified
        # Add other overrideable parameters
    }
    
    # Only apply non-None overrides
    for key, value in user_overrides.items():
        if value is not None:
            mom6_config[key] = value
            print(f"  User override: {key} = {value}")
    
    # 5. Write the configuration file
    output_file = config_dir / "MOM_input"
    self._write_mom6_namelist(output_file, mom6_config)
    
    print(f"  ✓ Generated MOM6 configuration: {output_file}")
    print(f"    Grid: {grid_params['name']} ({grid_params['NX']}x{grid_params['NY']})")
    
    # 6. Also save metadata in YAML for scripts to use
    metadata_file = config_dir / "mom6_metadata.yaml"
    with open(metadata_file, 'w') as f:
        yaml.dump({
            'grid_choice': grid_choice,
            'grid_parameters': grid_params,
            'user_overrides': {k: v for k, v in user_overrides.items() if v is not None},
        }, f)
```

## Advanced: User-Provided Grid

What if a user wants a custom grid not in the catalog?

```yaml
# questions/mom6_questions.yaml
questions:
  - id: mom6_grid_choice
    prompt: "Select MOM6 ocean grid resolution"
    type: choice
    required: true
    catalog: "mom6_grid_catalog.yaml"
    catalog_key: "grids"
    allow_custom: true  # New feature
    custom_followup: "mom6_custom_grid_questions.yaml"
```

```yaml
# questions/mom6_custom_grid_questions.yaml
# Only asked if user selects "custom"
questions:
  - id: mom6_custom_NX
    prompt: "Number of grid points in X direction"
    type: integer
    required: true
    validation:
      min: 100
      max: 10000
  
  - id: mom6_custom_NY
    prompt: "Number of grid points in Y direction"
    type: integer
    required: true
    validation:
      min: 100
      max: 10000
  
  - id: mom6_custom_DT
    prompt: "Ocean timestep (seconds)"
    type: integer
    required: true
    validation:
      min: 300
      max: 14400
```

Then in the config generator:

```python
def _generate_mom6_config(self, config_dir: Path):
    grid_choice = self.cfg.get('mom6_grid_choice', required=True)
    
    if grid_choice == 'custom':
        # Build grid_params from user answers
        grid_params = {
            'name': 'Custom grid',
            'NX': self.cfg.get('mom6_custom_NX', required=True),
            'NY': self.cfg.get('mom6_custom_NY', required=True),
            'DT_OCEAN': self.cfg.get('mom6_custom_DT', required=True),
            'NX_HALO': 4,
            'NY_HALO': 4,
            'NIGLOBAL': self.cfg.get('mom6_custom_NX'),
            'NJGLOBAL': self.cfg.get('mom6_custom_NY'),
            'layout': [1, 1],  # User would need to figure this out
        }
    else:
        # Look up from catalog
        grid_params = self.component_generator.get_grid_parameters('mom6', grid_choice)
    
    # ... rest of generation ...
```

This gives you maximum flexibility while still guiding users to validated configurations!


**User**
Some configuration options can be derived from other options using expressions (usually arithmetic).  What is the correct place to put such logic?


**ChatGSFC**
Excellent question! This gets at a fundamental design tension: **declarative configuration vs. computational logic**. Let me think through where different types of derivations should live.

## Types of Derived Values

First, let's categorize the kinds of derivations you might have:

### 1. Simple Arithmetic
```python
# MPI layout for ocean model
total_ocean_cores = layout_x * layout_y

# Coupling timestep must divide evenly
atmos_steps_per_coupling = coupling_interval / atmos_timestep
```

### 2. Component Requirements/Constraints
```python
# MOM6 requires NIGLOBAL == NX (consistency check)
# Atmosphere needs vertical levels for land model
land_levels = atmos_levels + 3
```

### 3. System/Resource Calculations
```python
# Total cores needed
total_cores = atmos_cores + ocean_cores + ice_cores

# Memory estimate
estimated_memory_gb = (NX * NY * NZ * 8) / (1024**3) * 1.2  # safety factor
```

### 4. Conditional Logic
```python
# If using data ocean, don't need ocean cores
ocean_cores = 0 if ocean_component == 'data_ocean' else layout_x * layout_y
```

## My Recommendation: Multi-Tier Approach

Different places for different types of logic:

```
┌─────────────────────────────────────────────────────┐
│ 1. Grid Catalog (Pre-computed, validated sets)     │
│    - Complex, component-expert knowledge            │
│    - Pre-validated combinations                     │
└─────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────┐
│ 2. Component Rules (Python classes in component)    │
│    - Component-specific constraints                 │
│    - Domain knowledge                               │
└─────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────┐
│ 3. Experiment Builder (Integration logic)          │
│    - Cross-component calculations                   │
│    - Resource totals                                │
└─────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────┐
│ 4. Script Config (Simple expressions in YAML)      │
│    - Path construction                              │
│    - String formatting                              │
└─────────────────────────────────────────────────────┘
```

## Implementation

### Tier 1: Grid Catalog (Pre-computed)

For complex, expert-validated combinations, pre-compute and store:

```yaml
# component_defaults/mom6_grid_catalog.yaml
grids:
  "025deg":
    name: "1/4 degree global"
    NX: 1440
    NY: 1080
    NIGLOBAL: 1440  # Derived: must equal NX
    NJGLOBAL: 1080  # Derived: must equal NY
    NX_HALO: 4
    NY_HALO: 4
    NK: 75  # Vertical levels
    
    # Computational parameters (derived by experts)
    DT_OCEAN: 3600  # Safe timestep for this resolution
    DT_THERM: 3600  # Thermodynamic timestep
    
    # MPI layout (carefully tuned for performance)
    layout: [48, 36]  # 1728 cores total
    layout_computed:
      total_cores: 1728  # 48 * 36
      cores_per_node: 48  # Assuming specific hardware
      nodes_required: 36  # 1728 / 48
    
    # Memory estimates (from profiling)
    memory_per_core_mb: 2500
    total_memory_gb: 4320  # (1728 * 2500) / 1024
```

**Why here?** These are validated, tested configurations. You don't want users deriving these—they need to be correct.

### Tier 2: Component Rules (Python Classes)

For component-specific logic that needs computation:

```python
# components/mom6/mom6_config_rules.py
"""
MOM6 configuration rules and derivations
Maintained by MOM6 component team
"""

from typing import Dict, Any
from pathlib import Path

class MOM6ConfigRules:
    """Encapsulates MOM6-specific configuration logic"""
    
    @staticmethod
    def validate_grid_consistency(config: Dict) -> None:
        """Validate that grid parameters are consistent"""
        nx = config.get('NX')
        niglobal = config.get('NIGLOBAL')
        
        if niglobal != nx:
            raise ValueError(
                f"MOM6 requires NIGLOBAL ({niglobal}) == NX ({nx})"
            )
        
        ny = config.get('NY')
        njglobal = config.get('NJGLOBAL')
        
        if njglobal != ny:
            raise ValueError(
                f"MOM6 requires NJGLOBAL ({njglobal}) == NY ({ny})"
            )
    
    @staticmethod
    def compute_layout_cores(layout: list) -> int:
        """Compute total cores from layout"""
        return layout[0] * layout[1]
    
    @staticmethod
    def suggest_layout(nx: int, ny: int, target_cores: int = None) -> list:
        """
        Suggest an optimal layout for given grid size
        
        Rules:
        - layout[0] should divide NX evenly
        - layout[1] should divide NY evenly
        - Total cores should be close to target_cores if specified
        """
        import math
        
        if target_cores is None:
            # Heuristic: aim for ~10,000 grid points per core
            points = nx * ny
            target_cores = max(1, points // 10000)
        
        # Find factors
        best_layout = [1, target_cores]
        best_score = float('inf')
        
        for layout_x in range(1, int(math.sqrt(target_cores)) + 1):
            if nx % layout_x == 0:  # Must divide evenly
                layout_y = target_cores // layout_x
                if ny % layout_y == 0:  # Must divide evenly
                    # Score based on aspect ratio and load balance
                    aspect_ratio = (nx / layout_x) / (ny / layout_y)
                    score = abs(1.0 - aspect_ratio)  # Prefer square domains
                    
                    if score < best_score:
                        best_score = score
                        best_layout = [layout_x, layout_y]
        
        return best_layout
    
    @staticmethod
    def compute_timestep_constraints(nx: int, ny: int, resolution_deg: float) -> Dict:
        """
        Compute timestep constraints based on grid resolution
        
        Uses CFL condition and other stability criteria
        """
        # Simplified CFL-based calculation
        # Real version would be more sophisticated
        dx_km = resolution_deg * 111  # Approximate km per degree
        
        # Wave speed in ocean ~200 m/s
        wave_speed_ms = 200
        dx_m = dx_km * 1000
        
        # CFL condition: dt < dx / wave_speed
        max_dt = dx_m / wave_speed_ms
        
        # Round to reasonable values
        recommended_dt = min(
            [3600, 7200, 14400],  # Common choices
            key=lambda x: abs(x - max_dt)
        )
        
        return {
            'max_dt_cfl': int(max_dt),
            'recommended_dt': recommended_dt,
            'warning_threshold': int(max_dt * 0.8)
        }
    
    @staticmethod
    def derive_all(base_config: Dict) -> Dict:
        """
        Derive all computable parameters from base configuration
        
        Args:
            base_config: Base configuration with NX, NY, etc.
        
        Returns:
            Complete configuration with derived values
        """
        config = base_config.copy()
        
        # Set NIGLOBAL, NJGLOBAL if not present
        if 'NIGLOBAL' not in config:
            config['NIGLOBAL'] = config['NX']
        if 'NJGLOBAL' not in config:
            config['NJGLOBAL'] = config['NY']
        
        # Validate
        MOM6ConfigRules.validate_grid_consistency(config)
        
        # Compute layout if not specified
        if 'layout' not in config:
            target_cores = config.get('target_cores', None)
            config['layout'] = MOM6ConfigRules.suggest_layout(
                config['NX'], config['NY'], target_cores
            )
        
        # Add computed layout info
        config['_derived'] = {
            'total_cores': MOM6ConfigRules.compute_layout_cores(config['layout']),
            'domain_size_x': config['NX'] // config['layout'][0],
            'domain_size_y': config['NY'] // config['layout'][1],
        }
        
        return config
```

Use in make_experiment.py:

```python
# make_experiment.py

from components.mom6.mom6_config_rules import MOM6ConfigRules

def _generate_mom6_config(self, config_dir: Path):
    """Generate MOM6 configuration with derived parameters"""
    
    # Get base parameters (from catalog or user)
    grid_choice = self.cfg.get('mom6_grid_choice', required=True)
    
    if grid_choice == 'custom':
        # User provided custom grid
        base_params = {
            'NX': self.cfg.get('mom6_custom_NX', required=True),
            'NY': self.cfg.get('mom6_custom_NY', required=True),
            'NK': self.cfg.get('mom6_custom_NK', 75),
            'NX_HALO': 4,
            'NY_HALO': 4,
            'target_cores': self.cfg.get('mom6_target_cores', 1000),
        }
        
        # Use component rules to derive everything else
        grid_params = MOM6ConfigRules.derive_all(base_params)
        
        print(f"  Custom MOM6 grid:")
        print(f"    Resolution: {grid_params['NX']}x{grid_params['NY']}")
        print(f"    Suggested layout: {grid_params['layout']}")
        print(f"    Total cores: {grid_params['_derived']['total_cores']}")
        
    else:
        # Use pre-validated catalog entry
        grid_params = self.component_generator.get_grid_parameters('mom6', grid_choice)
    
    # Load base template
    base_config = self._load_mom6_template()
    
    # Merge
    mom6_config = {
        **base_config,
        **grid_params,
    }
    
    # Apply user overrides
    if self.cfg.get('mom6_timestep'):
        # Check if user's timestep is safe
        nx, ny = mom6_config['NX'], mom6_config['NY']
        resolution = self.cfg.get('mom6_resolution_deg', 0.25)
        
        constraints = MOM6ConfigRules.compute_timestep_constraints(nx, ny, resolution)
        user_dt = self.cfg.get('mom6_timestep')
        
        if user_dt > constraints['max_dt_cfl']:
            print(f"  WARNING: User timestep ({user_dt}s) exceeds CFL limit "
                  f"({constraints['max_dt_cfl']}s)")
            print(f"  Recommended: {constraints['recommended_dt']}s")
            
            if self.cfg.get('strict_validation', True):
                raise ConfigurationError(
                    f"Timestep {user_dt}s is too large for stability. "
                    f"Maximum: {constraints['max_dt_cfl']}s"
                )
        
        mom6_config['DT_OCEAN'] = user_dt
    
    # Write configuration
    self._write_mom6_input(config_dir / "MOM_input", mom6_config)
```

### Tier 3: Experiment Builder (Cross-Component)

For integration logic that spans multiple components:

```python
# make_experiment.py

class ResourceCalculator:
    """Calculate total resource requirements across all components"""
    
    def __init__(self, config: Dict):
        self.config = config
        self.resources = {}
    
    def calculate_all(self) -> Dict:
        """Calculate total resource requirements"""
        
        # Get component requirements
        atmos_cores = self._get_atmosphere_cores()
        ocean_cores = self._get_ocean_cores()
        ice_cores = self._get_ice_cores()
        
        # Total cores
        total_cores = atmos_cores + ocean_cores + ice_cores
        
        # Adjust for coupling overhead
        coupling_overhead = int(total_cores * 0.05)  # 5% overhead
        total_cores += coupling_overhead
        
        # Round up to node boundary
        cores_per_node = self.config.get('cores_per_node', 48)
        nodes_required = (total_cores + cores_per_node - 1) // cores_per_node
        total_cores_allocated = nodes_required * cores_per_node
        
        # Memory estimates
        total_memory_gb = (
            self._get_atmosphere_memory() +
            self._get_ocean_memory() +
            self._get_ice_memory() +
            10  # Coupler overhead
        )
        
        # Time estimates
        simulated_time = self.config.get('simulation_length_days', 10)
        estimated_walltime = self._estimate_walltime(
            simulated_time, total_cores, self.config.get('resolution')
        )
        
        return {
            'cores': {
                'atmosphere': atmos_cores,
                'ocean': ocean_cores,
                'ice': ice_cores,
                'coupling_overhead': coupling_overhead,
                'total_requested': total_cores,
                'total_allocated': total_cores_allocated,
            },
            'nodes': {
                'cores_per_node': cores_per_node,
                'nodes_required': nodes_required,
            },
            'memory': {
                'total_gb': total_memory_gb,
                'per_node_gb': total_memory_gb / nodes_required,
            },
            'time': {
                'simulated_days': simulated_time,
                'estimated_walltime_hours': estimated_walltime,
                'suggested_walltime': self._round_walltime(estimated_walltime),
            }
        }
    
    def _get_ocean_cores(self) -> int:
        """Get ocean core count"""
        ocean_component = self.config.get('ocean_component')
        
        if ocean_component == 'data_ocean' or ocean_component == 'none':
            return 0
        
        if ocean_component == 'MOM6':
            grid_choice = self.config.get('mom6_grid_choice')
            
            if grid_choice == 'custom':
                # Custom grid - compute from layout
                layout = self.config.get('mom6_custom_layout', [1, 1])
                return layout[0] * layout[1]
            else:
                # From catalog
                catalog = self._load_catalog('mom6_grid_catalog.yaml')
                return catalog['grids'][grid_choice]['layout_computed']['total_cores']
        
        raise ValueError(f"Unknown ocean component: {ocean_component}")
    
    def _estimate_walltime(self, sim_days: int, total_cores: int, resolution: str) -> float:
        """
        Estimate walltime based on resolution and core count
        
        This would be based on actual benchmarks
        """
        # Simplified model: time = (complexity * days) / (cores * efficiency)
        
        complexity_factors = {
            'C48': 1.0,
            'C96': 4.0,
            'C192': 16.0,
            'C384': 64.0,
        }
        
        complexity = complexity_factors.get(resolution, 4.0)
        
        # Assume perfect scaling up to 1000 cores, then diminishing returns
        efficiency = 1.0 if total_cores < 1000 else (1000 / total_cores) ** 0.5
        
        # Base: C96 takes ~1 hour per sim-day on 1000 cores
        base_hours_per_day = 1.0
        
        hours = (complexity * sim_days * base_hours_per_day) / (total_cores * efficiency / 1000)
        
        return hours
    
    def _round_walltime(self, hours: float) -> str:
        """Round walltime to reasonable increment"""
        # Add 20% safety margin
        hours_with_margin = hours * 1.2
        
        # Round to common increments
        if hours_with_margin < 2:
            rounded = 2
        elif hours_with_margin < 4:
            rounded = 4
        elif hours_with_margin < 8:
            rounded = 8
        elif hours_with_margin < 12:
            rounded = 12
        else:
            # Round up to nearest 4 hours
            rounded = int((hours_with_margin + 3) // 4) * 4
        
        return f"{rounded}:00:00"


class ExperimentBuilder:
    def create_run_script(self):
        """Create batch submission script with computed resources"""
        
        # Calculate all resource requirements
        calc = ResourceCalculator(self.config)
        resources = calc.calculate_all()
        
        # Store for reference
        with open(self.exp_dir / "config" / "resources.yaml", 'w') as f:
            yaml.dump(resources, f)
        
        print(f"\n  Resource Requirements:")
        print(f"    Total cores: {resources['cores']['total_allocated']} "
              f"({resources['nodes']['nodes_required']} nodes)")
        print(f"    Estimated memory: {resources['memory']['total_gb']:.1f} GB")
        print(f"    Estimated walltime: {resources['time']['estimated_walltime_hours']:.1f}h")
        print(f"    Suggested: {resources['time']['suggested_walltime']}")
        
        # Generate batch script
        script_content = f"""#!/bin/bash
#SBATCH --job-name={self.exp_name}
#SBATCH --account={self.config.get('project_account', 'default')}
#SBATCH --nodes={resources['nodes']['nodes_required']}
#SBATCH --ntasks={resources['cores']['total_allocated']}
#SBATCH --time={resources['time']['suggested_walltime']}
#SBATCH --output={self.exp_dir}/logs/%j.out
#SBATCH --error={self.exp_dir}/logs/%j.err

# Resource breakdown:
# - Atmosphere: {resources['cores']['atmosphere']} cores
# - Ocean: {resources['cores']['ocean']} cores
# - Ice: {resources['cores']['ice']} cores
# - Coupling overhead: {resources['cores']['coupling_overhead']} cores

cd {self.exp_dir}

# Run model
mpirun -np {resources['cores']['total_requested']} ./model.exe
"""
        
        script_path = self.exp_dir / "scripts" / "run_model.sh"
        with open(script_path, 'w') as f:
            f.write(script_content)
        script_path.chmod(0o755)
```

### Tier 4: Simple Expressions in YAML (Avoid!)

While you *could* put expressions in YAML:

```yaml
# DON'T DO THIS - too much magic
mom6_config:
  NX: 1440
  NY: 1080
  NIGLOBAL: "${NX}"  # Tempting but bad idea
  total_cores: "${layout[0] * layout[1]}"  # Now you need an expression parser!
```

**Why avoid?** 
- Requires expression parser
- Hard to debug
- Not obvious what's computed vs static
- YAML should be data, not code

**Exception**: Simple string interpolation is OK:
```yaml
paths:
  output: "${experiment_root}/${experiment_name}/output"  # OK - just string substitution
```

## Summary: Where to Put Logic

| Type of Derivation | Where It Lives | Why |
|-------------------|---------------|-----|
| **Validated combinations** | Grid catalog (YAML) | Pre-computed by experts |
| **Component-specific rules** | Component Python class | Domain knowledge, validated |
| **Cross-component integration** | Experiment builder | System-level view |
| **Simple string construction** | Template substitution | Convenience |
| **Complex expressions** | ❌ Never in YAML | Keep logic in code |

## Example Flow:

```
User selects: "C96 resolution, MOM6 ocean"
                    ↓
Wizard looks up: mom6_grid_catalog.yaml → get NX=1440, NY=1080, layout=[48,36]
                    ↓
MOM6ConfigRules.derive_all() → validates consistency, computes derived values
                    ↓
ResourceCalculator → total_cores = 1728 (ocean) + 384 (atmos) = 2112
                    ↓
ResourceCalculator → nodes = ceil(2112 / 48) = 44 nodes
                    ↓
ResourceCalculator → walltime estimate = 4.5 hours → suggest 6:00:00
                    ↓
Generated run script with computed values
```

Does this structure make sense for your use case? The key principle is: **computation in code, data in YAML, pre-computed expert knowledge in catalogs**.


**User**
I want the set of model components to be flexible.   As such, I would prefer not to hardwire specific subsystems into top level tasks.  E.g., experiment_setup.py should not "know" about MOM per se.   Instead, I think there should be a configuration option that somehow provides the list of necessary components and we iterate over them and somehow then call the appropriate component-specific script.


**ChatGSFC**
Excellent architectural insight! You're absolutely right - hard-coding component names violates the open/closed principle and makes the system brittle. Let's design a **plugin-based component system**.

## Component Registry Architecture

```yaml
# registry.yaml (extended)
version: 1.0

# Component definitions
components:
  mom6:
    type: ocean
    name: "MOM6 Ocean Model"
    repository: "git@github.com:mom-ocean/MOM6.git"
    
    # Component's configuration handler
    config_module: "components.ocean.mom6.config_handler"
    config_class: "MOM6ConfigHandler"
    
    # Files this component provides
    wizard:
      questions: "components/ocean/mom6/wizard_questions.yaml"
      defaults: "components/ocean/mom6/wizard_defaults.yaml"
    
    grid_catalog: "components/ocean/mom6/mom6_grid_catalog.yaml"
    
    # What this component needs/provides
    provides:
      - ocean_state
      - sea_surface_temperature
      - ocean_currents
    
    requires:
      - atmosphere_fluxes  # optional
    
  data_ocean:
    type: ocean
    name: "Prescribed SST Ocean"
    config_module: "components.ocean.data_ocean.config_handler"
    config_class: "DataOceanConfigHandler"
    
    wizard:
      questions: "components/ocean/data_ocean/wizard_questions.yaml"
      defaults: "components/ocean/data_ocean/wizard_defaults.yaml"
    
    provides:
      - sea_surface_temperature
    
    requires: []
  
  geos_agcm:
    type: atmosphere
    name: "GEOS Atmosphere"
    config_module: "components.atmosphere.geos.config_handler"
    config_class: "GEOSConfigHandler"
    
    wizard:
      questions: "components/atmosphere/geos/wizard_questions.yaml"
      defaults: "components/atmosphere/geos/wizard_defaults.yaml"
    
    provides:
      - atmosphere_state
      - atmosphere_fluxes
    
    requires:
      - sea_surface_temperature
  
  cice6:
    type: ice
    name: "CICE6 Sea Ice Model"
    config_module: "components.ice.cice6.config_handler"
    config_class: "CICE6ConfigHandler"
    
    wizard:
      questions: "components/ice/cice6/wizard_questions.yaml"
    
    provides:
      - sea_ice_state
    
    requires:
      - atmosphere_fluxes
      - ocean_state

# Component combinations (optional - for validation)
validated_configurations:
  coupled_climate:
    description: "Fully coupled climate model"
    components:
      atmosphere: geos_agcm
      ocean: mom6
      ice: cice6
  
  atmosphere_only:
    description: "Atmosphere with prescribed SST"
    components:
      atmosphere: geos_agcm
      ocean: data_ocean
```

## Component Handler Interface

Define a standard interface that all components must implement:

```python
# component_interface.py
"""
Standard interface for model component configuration handlers
"""

from abc import ABC, abstractmethod
from typing import Dict, Any, List, Optional
from pathlib import Path

class ComponentConfigHandler(ABC):
    """
    Base class for component-specific configuration handlers
    
    Each component (MOM6, GEOS, CICE, etc.) provides a subclass
    that knows how to:
    - Validate its configuration
    - Generate its config files
    - Compute resource requirements
    - Link boundary conditions
    """
    
    def __init__(self, component_id: str, user_config: Dict[str, Any], 
                 model_root: Path):
        """
        Args:
            component_id: Component identifier (e.g., 'mom6')
            user_config: User's experiment configuration
            model_root: Path to model installation
        """
        self.component_id = component_id
        self.user_config = user_config
        self.model_root = model_root
        self.component_dir = model_root / "components" / self._get_component_path()
    
    @abstractmethod
    def _get_component_path(self) -> str:
        """Return the relative path to component directory"""
        pass
    
    @abstractmethod
    def validate_configuration(self) -> List[str]:
        """
        Validate component-specific configuration
        
        Returns:
            List of error messages (empty if valid)
        """
        pass
    
    @abstractmethod
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """
        Generate component configuration files
        
        Args:
            config_dir: Target directory for config files
            
        Returns:
            List of generated file paths
        """
        pass
    
    @abstractmethod
    def get_resource_requirements(self) -> Dict[str, Any]:
        """
        Calculate resource requirements for this component
        
        Returns:
            Dict with keys: cores, memory_gb, etc.
        """
        pass
    
    def link_boundary_conditions(self, input_dir: Path) -> None:
        """
        Link or copy boundary condition files
        
        Args:
            input_dir: Target input directory
            
        Default implementation does nothing - override if needed
        """
        pass
    
    def get_namelist_entries(self) -> Dict[str, Any]:
        """
        Get entries for master model namelist/config
        
        Returns:
            Dict of namelist parameters
        """
        return {}
    
    def post_setup_hook(self, exp_dir: Path) -> None:
        """
        Optional hook called after experiment setup
        
        Can be used for additional setup steps
        """
        pass
    
    @classmethod
    def get_grid_catalog(cls, model_root: Path) -> Optional[Path]:
        """Return path to grid catalog if component has one"""
        return None
    
    @classmethod
    def get_default_config(cls, model_root: Path) -> Dict[str, Any]:
        """Load default configuration for this component"""
        return {}


class ComponentManager:
    """Manages loading and executing component handlers"""
    
    def __init__(self, registry_file: str, model_root: Path):
        self.model_root = model_root
        
        with open(registry_file, 'r') as f:
            self.registry = yaml.safe_load(f)
        
        self.handlers = {}
    
    def load_component_handler(self, component_id: str, 
                               user_config: Dict[str, Any]) -> ComponentConfigHandler:
        """
        Dynamically load a component's config handler
        
        Args:
            component_id: Component identifier from registry
            user_config: User's experiment configuration
            
        Returns:
            Instance of component's config handler
        """
        if component_id not in self.registry['components']:
            raise ValueError(f"Unknown component: {component_id}")
        
        component_info = self.registry['components'][component_id]
        
        # Dynamic import
        module_path = component_info['config_module']
        class_name = component_info['config_class']
        
        # Import the module
        import importlib
        module = importlib.import_module(module_path)
        
        # Get the class
        handler_class = getattr(module, class_name)
        
        # Instantiate
        handler = handler_class(component_id, user_config, self.model_root)
        
        self.handlers[component_id] = handler
        return handler
    
    def get_components_by_type(self, component_type: str) -> List[str]:
        """Get all components of a given type"""
        return [
            comp_id for comp_id, comp_info in self.registry['components'].items()
            if comp_info.get('type') == component_type
        ]
    
    def get_active_components(self, user_config: Dict[str, Any]) -> List[str]:
        """
        Determine which components are active based on user config
        
        Args:
            user_config: User's experiment configuration
            
        Returns:
            List of active component IDs
        """
        active = []
        
        # Look for component selections in config
        for key, value in user_config.items():
            if key.endswith('_component') and value != 'none':
                # e.g., ocean_component: mom6 → activate mom6
                if value in self.registry['components']:
                    active.append(value)
        
        return active
    
    def validate_component_compatibility(self, components: List[str]) -> List[str]:
        """
        Check if components can work together
        
        Returns:
            List of compatibility issues (empty if compatible)
        """
        issues = []
        
        # Check provides/requires
        provided = set()
        required = set()
        
        for comp_id in components:
            comp_info = self.registry['components'][comp_id]
            provided.update(comp_info.get('provides', []))
            required.update(comp_info.get('requires', []))
        
        # Check for missing requirements
        missing = required - provided
        if missing:
            issues.append(f"Missing required interfaces: {missing}")
        
        # Check for duplicate types (e.g., two ocean models)
        type_counts = {}
        for comp_id in components:
            comp_type = self.registry['components'][comp_id]['type']
            type_counts[comp_type] = type_counts.get(comp_type, 0) + 1
        
        for comp_type, count in type_counts.items():
            if count > 1:
                issues.append(f"Multiple {comp_type} components specified")
        
        return issues
```

## Concrete Component Implementation

```python
# components/ocean/mom6/config_handler.py
"""
MOM6-specific configuration handler
"""

from pathlib import Path
from typing import Dict, Any, List
import yaml

from component_interface import ComponentConfigHandler

class MOM6ConfigHandler(ComponentConfigHandler):
    """Configuration handler for MOM6 ocean model"""
    
    def _get_component_path(self) -> str:
        return "ocean/mom6"
    
    def validate_configuration(self) -> List[str]:
        """Validate MOM6 configuration"""
        errors = []
        
        # Check required parameters
        if 'mom6_grid_choice' not in self.user_config:
            errors.append("MOM6 requires 'mom6_grid_choice' parameter")
        
        # Validate grid choice
        grid_choice = self.user_config.get('mom6_grid_choice')
        if grid_choice and grid_choice != 'custom':
            catalog = self._load_grid_catalog()
            if grid_choice not in catalog['grids']:
                errors.append(f"Unknown MOM6 grid: {grid_choice}")
        
        # Check custom grid parameters
        if grid_choice == 'custom':
            required = ['mom6_custom_NX', 'mom6_custom_NY']
            for param in required:
                if param not in self.user_config:
                    errors.append(f"Custom MOM6 grid requires '{param}'")
        
        return errors
    
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """Generate MOM6 configuration files"""
        generated = []
        
        # Get grid parameters
        grid_params = self._get_grid_parameters()
        
        # Load base template
        base_config = self._load_base_config()
        
        # Merge
        mom6_config = {
            **base_config,
            **grid_params,
        }
        
        # Apply user overrides
        user_overrides = {
            'DT_OCEAN': self.user_config.get('mom6_timestep'),
            'NK': self.user_config.get('mom6_vertical_levels'),
        }
        
        for key, value in user_overrides.items():
            if value is not None:
                mom6_config[key] = value
        
        # Write MOM_input file
        mom_input = config_dir / "MOM_input"
        self._write_mom_input(mom_input, mom6_config)
        generated.append(mom_input)
        
        # Write additional MOM6 config files
        for config_file in ['MOM_override', 'diag_table', 'data_table']:
            if self._has_template(config_file):
                output = config_dir / config_file
                self._generate_from_template(config_file, output, mom6_config)
                generated.append(output)
        
        # Save metadata
        metadata = config_dir / "mom6_metadata.yaml"
        with open(metadata, 'w') as f:
            yaml.dump({
                'component': 'mom6',
                'grid_choice': self.user_config.get('mom6_grid_choice'),
                'grid_parameters': grid_params,
            }, f)
        generated.append(metadata)
        
        return generated
    
    def get_resource_requirements(self) -> Dict[str, Any]:
        """Calculate MOM6 resource requirements"""
        grid_params = self._get_grid_parameters()
        
        layout = grid_params.get('layout', [1, 1])
        cores = layout[0] * layout[1]
        
        # Memory estimate based on grid size
        nx, ny, nk = grid_params['NX'], grid_params['NY'], grid_params.get('NK', 75)
        memory_per_core_mb = (nx * ny * nk * 8) / (cores * 1024 * 1024) * 1.5
        
        return {
            'cores': cores,
            'memory_per_core_mb': memory_per_core_mb,
            'total_memory_gb': (cores * memory_per_core_mb) / 1024,
            'layout': layout,
        }
    
    def link_boundary_conditions(self, input_dir: Path) -> None:
        """Link MOM6 boundary conditions"""
        grid_choice = self.user_config.get('mom6_grid_choice')
        
        if grid_choice == 'custom':
            print(f"  Custom MOM6 grid - no automatic BC linking")
            return
        
        # Get BC directory from catalog
        grid_params = self._get_grid_parameters()
        bc_dir_name = grid_params.get('boundary_condition_dir')
        
        if not bc_dir_name:
            return
        
        bc_base = Path(self.user_config.get('boundary_condition_base', 
                                            '/discover/nobackup/projects/gmao/esm/bc'))
        bc_source = bc_base / bc_dir_name
        
        if bc_source.exists():
            bc_link = input_dir / "mom6_bc"
            bc_link.symlink_to(bc_source)
            print(f"  ✓ Linked MOM6 boundary conditions: {bc_source}")
        else:
            print(f"  ⚠ MOM6 boundary conditions not found: {bc_source}")
    
    def _get_grid_parameters(self) -> Dict[str, Any]:
        """Get grid parameters from catalog or user input"""
        grid_choice = self.user_config.get('mom6_grid_choice')
        
        if grid_choice == 'custom':
            # Build from user input
            return {
                'name': 'Custom',
                'NX': self.user_config['mom6_custom_NX'],
                'NY': self.user_config['mom6_custom_NY'],
                'NK': self.user_config.get('mom6_custom_NK', 75),
                'NIGLOBAL': self.user_config['mom6_custom_NX'],
                'NJGLOBAL': self.user_config['mom6_custom_NY'],
                'NX_HALO': 4,
                'NY_HALO': 4,
                'layout': self.user_config.get('mom6_custom_layout', [1, 1]),
                'DT_OCEAN': self.user_config.get('mom6_custom_DT', 3600),
            }
        else:
            # Load from catalog
            catalog = self._load_grid_catalog()
            return catalog['grids'][grid_choice]
    
    def _load_grid_catalog(self) -> Dict:
        """Load MOM6 grid catalog"""
        catalog_path = self.component_dir / "mom6_grid_catalog.yaml"
        with open(catalog_path, 'r') as f:
            return yaml.safe_load(f)
    
    def _load_base_config(self) -> Dict:
        """Load base MOM6 configuration"""
        base_path = self.component_dir / "MOM_base_config.yaml"
        with open(base_path, 'r') as f:
            return yaml.safe_load(f)
    
    def _write_mom_input(self, output_path: Path, config: Dict) -> None:
        """Write MOM_input file in Fortran namelist format"""
        with open(output_path, 'w') as f:
            f.write("! MOM6 Input Configuration\n")
            f.write(f"! Generated for grid: {config.get('name', 'unknown')}\n\n")
            
            # Grid parameters
            f.write("! === Grid ===\n")
            for key in ['NX', 'NY', 'NIGLOBAL', 'NJGLOBAL', 'NX_HALO', 'NY_HALO']:
                f.write(f"{key} = {config[key]}\n")
            
            layout = config.get('layout', [1, 1])
            f.write(f"LAYOUT = {layout[0]}, {layout[1]}\n\n")
            
            # Timestep
            f.write("! === Time ===\n")
            f.write(f"DT_OCEAN = {config['DT_OCEAN']}\n\n")
            
            # Physics
            f.write("! === Physics ===\n")
            physics = config.get('physics', {})
            for key, value in physics.items():
                if isinstance(value, bool):
                    f.write(f"{key} = {str(value).upper()}\n")
                else:
                    f.write(f"{key} = {value}\n")
    
    @classmethod
    def get_grid_catalog(cls, model_root: Path) -> Path:
        """Return path to MOM6 grid catalog"""
        return model_root / "components" / "ocean" / "mom6" / "mom6_grid_catalog.yaml"
```

## Generic Experiment Builder

Now `make_experiment.py` doesn't know about specific components:

```python
#!/usr/bin/env python3
# make_experiment.py - Generic, component-agnostic

import yaml
from pathlib import Path
from typing import Dict, Any, List
import sys

from component_interface import ComponentManager

class ExperimentBuilder:
    """Generic experiment builder that works with any components"""
    
    def __init__(self, config_file: str, 
                 registry_file: str = "registry.yaml",
                 model_root: Path = None):
        """
        Args:
            config_file: User's experiment configuration (from wizard)
            registry_file: Component registry
            model_root: Model installation directory
        """
        self.config_file = config_file
        
        if model_root is None:
            import os
            model_root = Path(os.environ.get('MODEL_ROOT', Path.cwd()))
        
        self.model_root = model_root
        
        # Load configuration
        with open(config_file, 'r') as f:
            self.config = yaml.safe_load(f)
        
        # Initialize component manager
        self.component_mgr = ComponentManager(
            str(model_root / registry_file),
            model_root
        )
        
        # Determine active components
        self.active_components = self.component_mgr.get_active_components(self.config)
        
        print(f"Active components: {', '.join(self.active_components)}")
        
        # Validate component compatibility
        issues = self.component_mgr.validate_component_compatibility(self.active_components)
        if issues:
            print("ERROR: Component compatibility issues:")
            for issue in issues:
                print(f"  - {issue}")
            sys.exit(1)
        
        # Load component handlers
        self.handlers = {}
        for comp_id in self.active_components:
            handler = self.component_mgr.load_component_handler(comp_id, self.config)
            self.handlers[comp_id] = handler
        
        # Setup experiment directory
        self.exp_name = self.config['experiment_name']
        exp_root = Path(self.config.get('experiment_root', './experiments'))
        self.exp_dir = exp_root / self.exp_name
    
    def validate_all_components(self) -> bool:
        """Validate configuration for all active components"""
        print("\nValidating component configurations...")
        
        all_valid = True
        for comp_id, handler in self.handlers.items():
            errors = handler.validate_configuration()
            if errors:
                print(f"  ✗ {comp_id}: INVALID")
                for error in errors:
                    print(f"      - {error}")
                all_valid = False
            else:
                print(f"  ✓ {comp_id}: valid")
        
        return all_valid
    
    def create_experiment_directory(self):
        """Create experiment directory structure"""
        print(f"\nCreating experiment directory: {self.exp_dir}")
        
        # Standard subdirectories
        subdirs = self.config.get('experiment_subdirs',
                                  ['input', 'output', 'restart', 'scripts', 
                                   'logs', 'config'])
        
        if self.exp_dir.exists():
            overwrite = input(f"Experiment exists. Overwrite? [y/N]: ")
            if overwrite.lower() != 'y':
                print("Aborting.")
                sys.exit(1)
            import shutil
            shutil.rmtree(self.exp_dir)
        
        for subdir in subdirs:
            (self.exp_dir / subdir).mkdir(parents=True, exist_ok=True)
        
        print("  ✓ Directory structure created")
    
    def generate_component_configs(self):
        """Generate configuration files for all active components"""
        print("\nGenerating component configurations...")
        
        config_dir = self.exp_dir / "config"
        
        all_generated = []
        for comp_id, handler in self.handlers.items():
            print(f"\n  Component: {comp_id}")
            generated = handler.generate_config_files(config_dir)
            
            for file_path in generated:
                print(f"    ✓ {file_path.name}")
            
            all_generated.extend(generated)
        
        return all_generated
    
    def link_boundary_conditions(self):
        """Link boundary conditions for all components"""
        print("\nLinking boundary conditions...")
        
        input_dir = self.exp_dir / "input"
        
        for comp_id, handler in self.handlers.items():
            print(f"\n  Component: {comp_id}")
            handler.link_boundary_conditions(input_dir)
    
    def calculate_resources(self) -> Dict[str, Any]:
        """Calculate total resource requirements"""
        print("\nCalculating resource requirements...")
        
        total_resources = {
            'cores': 0,
            'total_memory_gb': 0,
            'components': {}
        }
        
        for comp_id, handler in self.handlers.items():
            comp_resources = handler.get_resource_requirements()
            
            print(f"\n  Component: {comp_id}")
            print(f"    Cores: {comp_resources['cores']}")
            print(f"    Memory: {comp_resources.get('total_memory_gb', 0):.1f} GB")
            
            total_resources['cores'] += comp_resources['cores']
            total_resources['total_memory_gb'] += comp_resources.get('total_memory_gb', 0)
            total_resources['components'][comp_id] = comp_resources
        
        # Add coupling overhead
        coupling_overhead = int(total_resources['cores'] * 0.05)
        total_resources['cores'] += coupling_overhead
        total_resources['coupling_overhead'] = coupling_overhead
        
        # Round to node boundaries
        cores_per_node = self.config.get('cores_per_node', 48)
        nodes_required = (total_resources['cores'] + cores_per_node - 1) // cores_per_node
        total_resources['nodes_required'] = nodes_required
        total_resources['total_cores_allocated'] = nodes_required * cores_per_node
        
        print(f"\n  Total:")
        print(f"    Cores: {total_resources['total_cores_allocated']} "
              f"({nodes_required} nodes)")
        print(f"    Memory: {total_resources['total_memory_gb']:.1f} GB")
        
        return total_resources
    
    def create_run_script(self, resources: Dict[str, Any]):
        """Create batch submission script"""
        print("\nCreating run script...")
        
        # Estimate walltime
        sim_days = self.config.get('simulation_length_days', 10)
        walltime = self._estimate_walltime(resources['cores'], sim_days)
        
        script_content = f"""#!/bin/bash
#SBATCH --job-name={self.exp_name}
#SBATCH --account={self.config.get('project_account', 'default')}
#SBATCH --nodes={resources['nodes_required']}
#SBATCH --ntasks={resources['total_cores_allocated']}
#SBATCH --time={walltime}
#SBATCH --output={self.exp_dir}/logs/%j.out
#SBATCH --error={self.exp_dir}/logs/%j.err

# Experiment: {self.exp_name}
# Components: {', '.join(self.active_components)}
# 
# Resource breakdown:
"""
        
        for comp_id, comp_res in resources['components'].items():
            script_content += f"#   {comp_id}: {comp_res['cores']} cores\n"
        
        script_content += f"#   Coupling: {resources['coupling_overhead']} cores\n\n"
        
        script_content += f"""
cd {self.exp_dir}

# Load environment
source {self.model_root}/environment.sh

# Run model
mpirun -np {resources['cores']} ./model.exe

# Post-processing
if [ $? -eq 0 ]; then
    echo "Model completed successfully"
    ./scripts/archive_results.sh
fi
"""
        
        script_path = self.exp_dir / "scripts" / "run_model.sh"
        with open(script_path, 'w') as f:
            f.write(script_content)
        script_path.chmod(0o755)
        
        print(f"  ✓ Created: {script_path}")
    
    def run_post_setup_hooks(self):
        """Run any component-specific post-setup hooks"""
        print("\nRunning post-setup hooks...")
        
        for comp_id, handler in self.handlers.items():
            handler.post_setup_hook(self.exp_dir)
    
    def save_metadata(self, resources: Dict[str, Any]):
        """Save experiment metadata"""
        from datetime import datetime
        import os
        
        metadata = {
            '_metadata': {
                'created_at': datetime.now().isoformat(),
                'created_by': os.environ.get('USER'),
                'model_root': str(self.model_root),
                'config_file': str(Path(self.config_file).absolute()),
            },
            'experiment_name': self.exp_name,
            'active_components': self.active_components,
            'resources': resources,
            'configuration': self.config,
        }
        
        metadata_file = self.exp_dir / "experiment_metadata.yaml"
        with open(metadata_file, 'w') as f:
            yaml.dump(metadata, f, default_flow_style=False)
        
        print(f"\n  ✓ Saved metadata: {metadata_file}")
    
    def build(self, verbose: bool = False):
        """Execute full experiment setup"""
        print("=" * 70)
        print(f"Building Experiment: {self.exp_name}")
        print("=" * 70)
        
        # Validate
        if not self.validate_all_components():
            print("\nERROR: Configuration validation failed")
            sys.exit(1)
        
        # Create structure
        self.create_experiment_directory()
        
        # Generate configs
        self.generate_component_configs()
        
        # Link BCs
        self.link_boundary_conditions()
        
        # Calculate resources
        resources = self.calculate_resources()
        
        # Create scripts
        self.create_run_script(resources)
        
        # Post-setup hooks
        self.run_post_setup_hooks()
        
        # Save metadata
        self.save_metadata(resources)
        
        print("\n" + "=" * 70)
        print("✓ Experiment setup complete!")
        print(f"  Directory: {self.exp_dir}")
        print(f"  Submit: cd {self.exp_dir}/scripts && sbatch run_model.sh")
        print("=" * 70)
    
    def _estimate_walltime(self, cores: int, sim_days: int) -> str:
        """Estimate walltime - simplified version"""
        # This would be more sophisticated in practice
        hours = max(2, sim_days * 0.5)  # Rough estimate
        hours_with_margin = int(hours * 1.2)
        return f"{hours_with_margin}:00:00"


def main():
    import argparse
    
    parser = argparse.ArgumentParser(
        description='Create experiment from configuration')
    parser.add_argument('config', help='Experiment configuration YAML')
    parser.add_argument('--registry', default='registry.yaml',
                       help='Component registry file')
    parser.add_argument('--model-root', type=Path,
                       help='Model installation directory')
    parser.add_argument('--verbose', '-v', action='store_true',
                       help='Verbose output')
    
    args = parser.parse_args()
    
    builder = ExperimentBuilder(
        args.config,
        registry_file=args.registry,
        model_root=args.model_root
    )
    
    builder.build(verbose=args.verbose)


if __name__ == '__main__':
    main()
```

## Adding a New Component

To add a new component (e.g., a different ocean model):

1. **Create directory structure:**
```
components/ocean/new_ocean/
├── __init__.py
├── config_handler.py          # Implements ComponentConfigHandler
├── wizard_questions.yaml
├── wizard_defaults.yaml
└── grid_catalog.yaml
```

2. **Implement handler:**
```python
# components/ocean/new_ocean/config_handler.py
from component_interface import ComponentConfigHandler

class NewOceanConfigHandler(ComponentConfigHandler):
    # Implement required methods
    pass
```

3. **Register in registry.yaml:**
```yaml
components:
  new_ocean:
    type: ocean
    name: "New Ocean Model"
    config_module: "components.ocean.new_ocean.config_handler"
    config_class: "NewOceanConfigHandler"
    # ...
```

That's it! The wizard and experiment builder automatically discover and use it.

## Benefits

✅ **No hardcoded component names** - all discovered from registry  
✅ **Easy to add new components** - just implement interface  
✅ **Component autonomy** - each component owns its logic  
✅ **Validation** - automatically checks compatibility  
✅ **Testable** - can test components independently  
✅ **Maintainable** - changes to one component don't affect others  

Does this plugin architecture work for your needs?


**User**
I think so.  Can you provide an example of what the community questions for the coupled ocean scenario would look like as well as the intermediate generated configs?


**ChatGSFC**
Excellent! Let me show you a complete example for a coupled climate community workflow.

## Community-Specific Questions

```yaml
# communities/climate/questions.yaml
# Climate modeling community's high-level questions

version: 1.0
community: climate
description: "Questions for coupled climate modeling experiments"

questions:
  - id: experiment_name
    prompt: "Experiment name"
    type: string
    required: true
    validation:
      pattern: "^[a-zA-Z0-9_-]+$"
      message: "Use only letters, numbers, hyphens, and underscores"
    help: "Short descriptive name for your experiment (e.g., historical_run_001)"
  
  - id: experiment_type
    prompt: "Type of climate experiment"
    type: choice
    required: true
    options:
      - value: "historical"
        label: "Historical (1850-2014)"
        parameters:
          simulation_start_year: 1850
          simulation_end_year: 2014
          forcing_scenario: "historical"
      
      - value: "amip"
        label: "AMIP - Atmosphere only with observed SST"
        parameters:
          simulation_start_year: 1979
          simulation_end_year: 2014
          forcing_scenario: "amip"
          ocean_component: "data_ocean"
      
      - value: "control"
        label: "Pre-industrial control"
        parameters:
          simulation_start_year: 1
          simulation_end_year: 500
          forcing_scenario: "piControl"
      
      - value: "scenario"
        label: "Future scenario (SSP)"
        followup: "climate_scenario_questions.yaml"
  
  - id: resolution_class
    prompt: "Model resolution class"
    type: choice
    required: true
    options:
      - value: "low"
        label: "Low resolution - Fast, for testing (C48 atmosphere, 1° ocean)"
        parameters:
          atmosphere_resolution: "C48"
          ocean_resolution_hint: "1deg"
      
      - value: "standard"
        label: "Standard resolution - Production climate (C96 atmosphere, 1° ocean)"
        parameters:
          atmosphere_resolution: "C96"
          ocean_resolution_hint: "1deg"
      
      - value: "high"
        label: "High resolution - Detailed (C192 atmosphere, 0.25° ocean)"
        parameters:
          atmosphere_resolution: "C192"
          ocean_resolution_hint: "025deg"
  
  - id: ocean_model_choice
    prompt: "Ocean model configuration"
    type: choice
    required: true
    options:
      - value: "mom6"
        label: "MOM6 - Fully coupled dynamical ocean"
        followup: "questions/mom6_questions.yaml"
        parameters:
          ocean_component: "mom6"
      
      - value: "data_ocean"
        label: "Data Ocean - Prescribed SST (AMIP-style)"
        followup: "questions/data_ocean_questions.yaml"
        parameters:
          ocean_component: "data_ocean"
  
  - id: include_sea_ice
    prompt: "Include interactive sea ice model?"
    type: confirm
    required: true
    default: true
    conditional:
      - if: "ocean_component == 'mom6'"
        then: true
      - if: "ocean_component == 'data_ocean'"
        then: false
  
  - id: ice_component
    prompt: "Sea ice model"
    type: choice
    required: false
    show_if: "include_sea_ice == true"
    options:
      - value: "cice6"
        label: "CICE6 - Community Ice CodE"
        followup: "questions/cice6_questions.yaml"
      
      - value: "none"
        label: "No sea ice model"
    default: "cice6"
  
  - id: output_frequency
    prompt: "Primary output frequency"
    type: choice
    required: true
    options:
      - value: "monthly"
        label: "Monthly - Standard for climate"
      - value: "daily"
        label: "Daily - More detailed"
      - value: "6hourly"
        label: "6-hourly - High frequency"
  
  - id: diagnostic_level
    prompt: "Diagnostic output level"
    type: choice
    required: true
    default: "standard"
    options:
      - value: "minimal"
        label: "Minimal - Only essential fields (smallest files)"
      - value: "standard"
        label: "Standard - Common analysis fields"
      - value: "comprehensive"
        label: "Comprehensive - All available diagnostics (large files)"
  
  - id: project_account
    prompt: "Project account code for compute charging"
    type: string
    required: true
    help: "Your allocation account (e.g., s1234)"
  
  - id: experiment_description
    prompt: "Brief description of this experiment"
    type: string
    required: false
    help: "Optional: What scientific question are you addressing?"
```

```yaml
# communities/climate/climate_scenario_questions.yaml
# Follow-up questions for future scenario experiments

version: 1.0
question_set: "climate_scenario"

questions:
  - id: ssp_scenario
    prompt: "Select SSP scenario"
    type: choice
    required: true
    options:
      - value: "ssp126"
        label: "SSP1-2.6 - Low emissions"
        parameters:
          forcing_scenario: "ssp126"
          simulation_start_year: 2015
          simulation_end_year: 2100
      
      - value: "ssp245"
        label: "SSP2-4.5 - Medium emissions"
        parameters:
          forcing_scenario: "ssp245"
          simulation_start_year: 2015
          simulation_end_year: 2100
      
      - value: "ssp370"
        label: "SSP3-7.0 - High emissions"
        parameters:
          forcing_scenario: "ssp370"
          simulation_start_year: 2015
          simulation_end_year: 2100
      
      - value: "ssp585"
        label: "SSP5-8.5 - Very high emissions"
        parameters:
          forcing_scenario: "ssp585"
          simulation_start_year: 2015
          simulation_end_year: 2100
```

```yaml
# questions/mom6_questions.yaml
# MOM6-specific questions (lives in MOM6 component area)

version: 1.0
question_set: "mom6_config"
component: "mom6"

questions:
  - id: mom6_grid_choice
    prompt: "MOM6 ocean grid resolution"
    type: choice
    required: true
    catalog: "mom6_grid_catalog.yaml"
    catalog_key: "grids"
    # Catalog will provide options, but we can also hint based on community choice
    filter_by: "ocean_resolution_hint"  # Use hint from community questions
  
  - id: mom6_vertical_coordinate
    prompt: "Vertical coordinate system"
    type: choice
    required: false
    default: "z_star"
    options:
      - value: "z_star"
        label: "Z* (quasi-Eulerian) - Standard choice"
      - value: "sigma"
        label: "Sigma (terrain-following)"
      - value: "isopycnal"
        label: "Isopycnal (density-following)"
  
  - id: mom6_mixing_scheme
    prompt: "Vertical mixing parameterization"
    type: choice
    required: false
    default: "KPP"
    options:
      - value: "KPP"
        label: "KPP - K-Profile Parameterization (recommended)"
      - value: "EPBL"
        label: "EPBL - Energetic PBL"
      - value: "GGL90"
        label: "GGL90 - TKE-based"
  
  - id: mom6_use_tides
    prompt: "Include tidal forcing?"
    type: confirm
    required: false
    default: false
    help: "Tides add realism but increase computational cost"
```

```yaml
# questions/cice6_questions.yaml
# CICE6 sea ice model questions

version: 1.0
question_set: "cice6_config"
component: "cice6"

questions:
  - id: cice6_ice_categories
    prompt: "Number of ice thickness categories"
    type: choice
    required: false
    default: 5
    options:
      - value: 1
        label: "1 category - Fastest, least realistic"
      - value: 5
        label: "5 categories - Standard (recommended)"
      - value: 7
        label: "7 categories - More detailed"
    help: "More categories = better representation of ice thickness distribution"
  
  - id: cice6_snow_layers
    prompt: "Number of snow layers on ice"
    type: integer
    required: false
    default: 1
    validation:
      min: 1
      max: 5
```

```yaml
# questions/data_ocean_questions.yaml
# Prescribed SST ocean questions

version: 1.0
question_set: "data_ocean_config"
component: "data_ocean"

questions:
  - id: sst_dataset
    prompt: "SST dataset to use"
    type: choice
    required: true
    options:
      - value: "reynolds_oi"
        label: "Reynolds OI - Weekly, 1981-present"
      - value: "hadisst"
        label: "HadISST - Monthly, 1870-present"
      - value: "ersst"
        label: "ERSST - Monthly, 1854-present"
  
  - id: sst_interp_method
    prompt: "Temporal interpolation method"
    type: choice
    required: false
    default: "linear"
    options:
      - value: "linear"
        label: "Linear interpolation"
      - value: "cosine"
        label: "Cosine interpolation (smoother)"
```

## Example Wizard Session

```bash
$ python wizard.py --community climate --output my_climate_run.yaml
```

```
====================================================================
Earth System Model Configuration Wizard
====================================================================

Community: climate
  Loaded community defaults for 'climate'
  Loaded script defaults from make_experiment.defaults.yaml

? Experiment name: coupled_historical_test_001

? Type of climate experiment: 
  Historical (1850-2014)
❯ AMIP - Atmosphere only with observed SST
  Pre-industrial control
  Future scenario (SSP)

# User selects "Historical"
    Setting simulation_start_year = 1850
    Setting simulation_end_year = 2014
    Setting forcing_scenario = historical

? Model resolution class: 
  Low resolution - Fast, for testing (C48 atmosphere, 1° ocean)
❯ Standard resolution - Production climate (C96 atmosphere, 1° ocean)
  High resolution - Detailed (C192 atmosphere, 0.25° ocean)

# User selects "Standard"
    Setting atmosphere_resolution = C96
    Setting ocean_resolution_hint = 1deg

? Ocean model configuration: 
❯ MOM6 - Fully coupled dynamical ocean
  Data Ocean - Prescribed SST (AMIP-style)

# User selects "MOM6"
    Setting ocean_component = mom6

? Include interactive sea ice model? (Y/n): y

? Sea ice model: 
❯ CICE6 - Community Ice CodE
  No sea ice model

# User selects "CICE6"

────────────────────────────────────────────────────────────────────
Following up with MOM6 configuration...
────────────────────────────────────────────────────────────────────

? MOM6 ocean grid resolution: 
  1/2 degree (720x540) - Fast testing
❯ 1 degree (360x200) - Standard climate runs
  1/4 degree (1440x1080) - High resolution climate

# User selects "1 degree"

? Vertical coordinate system: Z* (quasi-Eulerian) - Standard choice

? Vertical mixing parameterization: KPP - K-Profile Parameterization (recommended)

? Include tidal forcing? (y/N): n

────────────────────────────────────────────────────────────────────
Following up with CICE6 configuration...
────────────────────────────────────────────────────────────────────

? Number of ice thickness categories: 5 categories - Standard (recommended)

? Number of snow layers on ice: [1]: 1

────────────────────────────────────────────────────────────────────
Continuing with main configuration...
────────────────────────────────────────────────────────────────────

? Primary output frequency: 
  Monthly - Standard for climate
❯ Daily - More detailed
  6-hourly - High frequency

# User selects "Monthly"

? Diagnostic output level: Standard - Common analysis fields

? Project account code for compute charging: s1234

? Brief description of this experiment: Testing coupled historical run with standard resolution

✓ Configuration saved to: my_climate_run.yaml
```

## Generated Configuration File

```yaml
# my_climate_run.yaml
# Generated by wizard.py
# Created: 2026-01-10T14:32:15

# Basic experiment info
experiment_name: coupled_historical_test_001
experiment_description: Testing coupled historical run with standard resolution
project_account: s1234

# Experiment type parameters (from community question choice)
experiment_type: historical
simulation_start_year: 1850
simulation_end_year: 2014
forcing_scenario: historical

# Resolution (from community question choice)
resolution_class: standard
atmosphere_resolution: C96
ocean_resolution_hint: 1deg

# Component selection
ocean_component: mom6
include_sea_ice: true
ice_component: cice6

# MOM6 configuration
mom6_grid_choice: 1deg
mom6_vertical_coordinate: z_star
mom6_mixing_scheme: KPP
mom6_use_tides: false

# CICE6 configuration
cice6_ice_categories: 5
cice6_snow_layers: 1

# Output configuration
output_frequency: monthly
diagnostic_level: standard

# Derived/default values (from community defaults)
cores_per_node: 48
boundary_condition_base: /discover/nobackup/projects/gmao/esm/boundary_conditions
experiment_root: /discover/nobackup/${USER}/experiments
archive_root: /archive/u/${USER}/climate_experiments
overwrite_policy: prompt
```

## Running make_experiment.py

```bash
$ python make_experiment.py my_climate_run.yaml
```

```
======================================================================
Building Experiment: coupled_historical_test_001
======================================================================

Active components: geos_agcm, mom6, cice6

Validating component configurations...
  ✓ geos_agcm: valid
  ✓ mom6: valid
  ✓ cice6: valid

Creating experiment directory: /discover/nobackup/username/experiments/coupled_historical_test_001
  ✓ Directory structure created

Generating component configurations...

  Component: geos_agcm
    ✓ AGCM.rc
    ✓ CAP.rc
    ✓ HISTORY.rc
    ✓ agcm_metadata.yaml

  Component: mom6
  Using MOM6 grid: 1 degree Mercator (360x200)
    Resolution: 360 x 200
    Timestep: 3600s
    ✓ MOM_input
    ✓ MOM_override
    ✓ diag_table
    ✓ data_table
    ✓ mom6_metadata.yaml

  Component: cice6
    ✓ ice_in
    ✓ cice6_metadata.yaml

Linking boundary conditions...

  Component: geos_agcm
    ✓ Linked atmosphere boundary conditions for C96

  Component: mom6
    ✓ Linked MOM6 boundary conditions: /discover/.../mom6_grids/1deg

  Component: cice6
    ✓ Linked CICE6 initial conditions

Calculating resource requirements...

  Component: geos_agcm
    Cores: 384
    Memory: 45.6 GB

  Component: mom6
    Cores: 180
    Memory: 28.8 GB

  Component: cice6
    Cores: 48
    Memory: 8.2 GB

  Total:
    Cores: 672 (14 nodes)
    Memory: 82.6 GB

Creating run script...
  ✓ Created: /discover/.../coupled_historical_test_001/scripts/run_model.sh

Running post-setup hooks...

  ✓ Saved metadata: /discover/.../coupled_historical_test_001/experiment_metadata.yaml

======================================================================
✓ Experiment setup complete!
  Directory: /discover/nobackup/username/experiments/coupled_historical_test_001
  Submit: cd /discover/.../coupled_historical_test_001/scripts && sbatch run_model.sh
======================================================================
```

## Generated Component Configuration Files

### Experiment Directory Structure

```
coupled_historical_test_001/
├── config/
│   ├── experiment_metadata.yaml      # Full metadata
│   ├── script_config.yaml            # Script-specific settings
│   │
│   ├── AGCM.rc                       # GEOS atmosphere config
│   ├── CAP.rc                        # Coupling config
│   ├── HISTORY.rc                    # Output config
│   ├── agcm_metadata.yaml           # GEOS metadata
│   │
│   ├── MOM_input                     # MOM6 main config
│   ├── MOM_override                  # MOM6 overrides
│   ├── diag_table                    # MOM6 diagnostics
│   ├── data_table                    # MOM6 data sources
│   ├── mom6_metadata.yaml           # MOM6 metadata
│   │
│   ├── ice_in                        # CICE6 namelist
│   └── cice6_metadata.yaml          # CICE6 metadata
│
├── scripts/
│   ├── run_model.sh                  # Main run script
│   ├── archive_results.sh            # Wrapper to archive script
│   └── postprocess.sh                # Wrapper to postprocess
│
├── input/                            # Symlinks to boundary conditions
│   ├── grid_c96/                     # Atmosphere grid
│   ├── mom6_bc/                      # MOM6 boundary conditions
│   └── cice6_ic/                     # CICE6 initial conditions
│
├── output/                           # Model output (created at runtime)
├── restart/                          # Restart files
└── logs/                             # Job logs
```

### config/MOM_input (Generated)

```fortran
! MOM6 Input Configuration
! Generated by MOM6ConfigHandler for experiment: coupled_historical_test_001
! Grid: 1 degree Mercator (360x200)
! Component: mom6

! === Grid Configuration ===
NX = 360
NY = 200
NX_HALO = 4
NY_HALO = 4
NIGLOBAL = 360
NJGLOBAL = 200
LAYOUT = 18, 10
IO_LAYOUT = 1, 1

! === Time Stepping ===
DT_OCEAN = 3600
DT_THERM = 3600
DIABATIC_FIRST = True

! === Vertical Coordinate ===
COORD_CONFIG = "Z_STAR"
NK = 50

! === Physics - Mixing ===
KVML = 1.0E-4
KD = 1.0E-5
KDML = 1.0E-4

! From user selection: KPP mixing
USE_KPP = True
KPP_CONFIG = "standard"

! === Physics - Advection ===
THICKNESSDIFFUSE = True
THICKNESSDIFFUSE_FIRST = True

! === Forcing ===
! Historical forcing scenario
RESTORE_SALINITY = True
SALIN_RESTORE_TIMESCALE = 10.0

! No tidal forcing (user choice)
TIDES = False

! === Equation of State ===
EQN_OF_STATE = "WRIGHT"

! === Boundary Conditions ===
INPUTDIR = "INPUT"
TOPO_FILE = "ocean_topog.nc"
TOPO_CONFIG = "file"
```

### config/mom6_metadata.yaml

```yaml
# MOM6 component metadata
# Generated by MOM6ConfigHandler

component: mom6
component_type: ocean
grid_choice: 1deg

grid_parameters:
  name: "1 degree Mercator"
  description: "Standard resolution for climate modeling"
  NX: 360
  NY: 200
  NK: 50
  NIGLOBAL: 360
  NJGLOBAL: 200
  NX_HALO: 4
  NY_HALO: 4
  DT_OCEAN: 3600
  layout: [18, 10]
  boundary_condition_dir: "mom6_grids/1deg"

user_choices:
  vertical_coordinate: z_star
  mixing_scheme: KPP
  use_tides: false

derived_parameters:
  total_cores: 180
  domain_size_x: 20
  domain_size_y: 20
  memory_per_core_mb: 164
  total_memory_gb: 28.8

validation:
  grid_consistency: passed
  timestep_cfl: passed
  layout_divisibility: passed
```

### config/ice_in (CICE6 Namelist)

```fortran
&setup_nml
  days_per_year  = 365
  year_init      = 1850
  istep0         = 0
  dt             = 3600.0
  npt            = 999999
  ndtd           = 1
  runtype        = 'initial'
  ice_ic         = 'default'
  restart        = .false.
  restart_dir    = './restart/'
  restart_file   = 'iced'
  dumpfreq       = 'y'
  dumpfreq_n     = 1
  dump_last      = .true.
  histfreq       = 'm','x','x','x','x'
  histfreq_n     = 1,1,1,1,1
/

&grid_nml
  grid_format  = 'nc'
  grid_type    = 'tripole'
  grid_file    = 'INPUT/cice_grid.nc'
  kmt_file     = 'INPUT/cice_kmt.nc'
/

&domain_nml
  nprocs = 48
  processor_shape   = 'square-ice'
  distribution_type = 'cartesian'
  distribution_wgt  = 'latitude'
  ew_boundary_type  = 'cyclic'
  ns_boundary_type  = 'tripole'
/

&ice_nml
  kitd              = 1
  kstrength         = 1
  krdg_partic       = 1
  krdg_redist       = 1
  advection         = 'remap'
  ncat              = 5
  nilyr             = 4
  nslyr             = 1
/

&thermo_nml
  kitd            = 1
  ktherm          = 2
  conduct         = 'bubbly'
  a_rapid_mode    =  0.5e-3
  Rac_rapid_mode  =   10.0
  aspect_rapid_mode = 1.0
  dSdt_slow_mode  = -5.0e-8
  phi_c_slow_mode =    0.05
  phi_i_mushy     =    0.85
/
```

### config/script_config.yaml

```yaml
# Script-specific configuration
# Extracted from experiment config for workflow scripts

experiment_name: coupled_historical_test_001
experiment_dir: /discover/nobackup/username/experiments/coupled_historical_test_001
model_root: /discover/nobackup/projects/gmao/esm/v2.5

# Component information
components:
  - geos_agcm
  - mom6
  - cice6

# Archive settings
archive:
  destination: /archive/u/username/climate_experiments/coupled_historical_test_001
  compress: true
  compress_format: gzip
  cleanup_after_archive: false
  verify_checksums: true

# Postprocessing settings
postprocess:
  output_frequency: monthly
  diagnostic_level: standard
  
  variables_to_process:
    atmosphere:
      - T
      - U
      - V
      - PS
      - PRECT
    ocean:
      - SST
      - SSS
      - SSH
      - TEMP
      - SALT
    ice:
      - aice
      - hi
      - hs
  
  plot_types:
    - timeseries
    - global_maps
    - zonal_means
  
  regrid_output: false

# Simulation period
simulation:
  start_year: 1850
  end_year: 2014
  calendar: gregorian
  forcing_scenario: historical

# Resource tracking
resources:
  cores_allocated: 672
  nodes_allocated: 14
  walltime_requested: "12:00:00"
```

### config/experiment_metadata.yaml

```yaml
# Complete experiment metadata
# Generated by make_experiment.py

_metadata:
  created_at: "2026-01-10T14:45:23"
  created_by: username
  model_root: /discover/nobackup/projects/gmao/esm/v2.5
  model_version: v2.5.0
  script_version: 1.0.0
  config_file: /home/username/my_climate_run.yaml

experiment_name: coupled_historical_test_001
experiment_description: Testing coupled historical run with standard resolution
experiment_type: historical
project_account: s1234

# Active components and their metadata
active_components:
  - geos_agcm
  - mom6
  - cice6

component_metadata:
  geos_agcm:
    type: atmosphere
    resolution: C96
    config_files:
      - AGCM.rc
      - CAP.rc
      - HISTORY.rc
  
  mom6:
    type: ocean
    grid: 1deg
    grid_size: [360, 200, 50]
    config_files:
      - MOM_input
      - MOM_override
      - diag_table
  
  cice6:
    type: ice
    categories: 5
    config_files:
      - ice_in

# Resource allocation
resources:
  cores:
    geos_agcm: 384
    mom6: 180
    cice6: 48
    coupling_overhead: 60
    total_requested: 672
    total_allocated: 672
  
  nodes:
    cores_per_node: 48
    nodes_required: 14
  
  memory:
    total_gb: 82.6
    per_node_gb: 5.9
  
  time:
    estimated_walltime_hours: 10.2
    suggested_walltime: "12:00:00"

# Full user configuration (from wizard)
configuration:
  experiment_name: coupled_historical_test_001
  experiment_type: historical
  simulation_start_year: 1850
  simulation_end_year: 2014
  forcing_scenario: historical
  resolution_class: standard
  atmosphere_resolution: C96
  ocean_resolution_hint: 1deg
  ocean_component: mom6
  mom6_grid_choice: 1deg
  mom6_vertical_coordinate: z_star
  mom6_mixing_scheme: KPP
  mom6_use_tides: false
  include_sea_ice: true
  ice_component: cice6
  cice6_ice_categories: 5
  cice6_snow_layers: 1
  output_frequency: monthly
  diagnostic_level: standard
  project_account: s1234
  experiment_description: Testing coupled historical run with standard resolution

# Validation results
validation:
  timestamp: "2026-01-10T14:45:20"
  all_valid: true
  component_validations:
    geos_agcm: []
    mom6: []
    cice6: []
  compatibility_issues: []
```

## Key Features Demonstrated

1. **High-level community questions** → Simple choices for scientists
2. **Automatic parameter expansion** → Selected option brings in multiple parameters
3. **Conditional followups** → MOM6 questions only if MOM6 selected
4. **Component-agnostic design** → make_experiment.py doesn't know about MOM6 specifically
5. **Rich metadata** → Everything tracked for reproducibility
6. **Multiple config formats** → YAML metadata + Fortran namelists + RC files
7. **Derived parameters** → NX, NY appear in MOM_input without user entering them
8. **Traceable provenance** → Can see what wizard choices led to each config value

Does this show the complete flow you were looking for?


**User**
yes.


**ChatGSFC**
Great! I'm glad this architecture makes sense for your needs.

To summarize what we've designed, you now have:

## Core Architecture

1. **Component Registry (`registry.yaml`)** - Central catalog of all available components with their handlers, questions, and catalogs

2. **Component Interface** - Standard Python ABC that all components implement:
   - `validate_configuration()`
   - `generate_config_files()`
   - `get_resource_requirements()`
   - `link_boundary_conditions()`

3. **Multi-Layer Defaults** with clear precedence:
   - User config > Community overrides > Question defaults > Component defaults

4. **Wizard System** using `questionary`:
   - Community-specific high-level questions
   - Component-specific detailed questions
   - Dynamic followups based on choices
   - Grid catalogs for validated configurations

5. **Generic Workflow Scripts** that discover and iterate over active components without hardcoding component names

6. **Configuration Flow**:
   ```
   Wizard Questions → Experiment Config → Component Handlers → Config Files
   ```

7. **Separation of Concerns**:
   - **Installation**: Scripts and component handlers (one copy, referenced)
   - **Experiment**: Generated configs and wrappers (copied, modifiable)
   - **Catalogs**: Pre-validated parameter sets (maintained by experts)
   - **Rules**: Component-specific logic in Python classes

This gives you a flexible, extensible system where:
- Adding new components doesn't require changing top-level scripts
- Each component owns its configuration logic
- Communities can define their own defaults and questions
- Scientists work with high-level concepts, not low-level parameters
- Everything is traceable and reproducible

Is there any particular aspect you'd like to dive deeper into, or shall we consider this design complete?


**User**
I think that your solution is not fully exploiting the potential for hierarchical representation in the intermediate YAML.  E.g., instead of prefacing all MOM6 keys with `mom6_` would it not be better for MOM6 to be a key for a dictionary of mom6 options (with no prefix on the latter)


**ChatGSFC**
You're absolutely right! That's much cleaner and more maintainable. Let me refactor to use proper hierarchical YAML structure.

## Hierarchical Configuration Structure

### Wizard Output (Improved)

```yaml
# my_climate_run.yaml
# Generated by wizard.py

# Top-level experiment metadata
experiment:
  name: coupled_historical_test_001
  description: Testing coupled historical run with standard resolution
  type: historical
  created_at: "2026-01-10T14:32:15"

# Simulation parameters
simulation:
  start_year: 1850
  end_year: 2014
  forcing_scenario: historical
  calendar: gregorian

# Project/account info
project:
  account: s1234
  allocation: climate_modeling

# Global resolution hints (high-level)
resolution:
  class: standard
  atmosphere: C96
  ocean_hint: 1deg

# Active components
components:
  atmosphere: geos_agcm
  ocean: mom6
  ice: cice6

# Component-specific configurations (hierarchical, no prefixes!)
geos_agcm:
  resolution: C96
  vertical_levels: 72
  physics_package: moist_v2
  radiation:
    scheme: RRTMG
    timestep: 3600
  convection:
    scheme: RAS
  output:
    frequency: monthly
    variables:
      - T
      - U
      - V
      - PS
      - PRECT

mom6:
  grid:
    choice: 1deg
    nx: 360
    ny: 200
    nz: 50
  coordinate:
    vertical: z_star
  physics:
    mixing_scheme: KPP
    equation_of_state: WRIGHT
    use_tides: false
  timestep:
    ocean: 3600
    thermodynamics: 3600
  output:
    diagnostics:
      - SST
      - SSS
      - SSH
      - TEMP
      - SALT

cice6:
  grid:
    inherit_from: mom6  # Use same grid as ocean
  ice:
    categories: 5
    thickness_distribution: lipscomb2001
  snow:
    layers: 1
  physics:
    thermodynamics: mushy_layer
    dynamics: evp
  output:
    frequency: monthly
    variables:
      - aice
      - hi
      - hs

# Output configuration (cross-component)
output:
  frequency: monthly
  diagnostic_level: standard
  format: netcdf4
  compression: true

# System configuration
system:
  cores_per_node: 48
  scratch_root: /discover/nobackup
  archive_root: /archive/u

# Paths (can use templating)
paths:
  experiment_root: ${system.scratch_root}/${USER}/experiments
  boundary_conditions: /discover/nobackup/projects/gmao/esm/boundary_conditions
  archive_destination: ${system.archive_root}/${USER}/climate_experiments
```

## Updated Component Handler Interface

```python
# component_interface.py (updated)

from abc import ABC, abstractmethod
from typing import Dict, Any, List, Optional
from pathlib import Path

class ComponentConfigHandler(ABC):
    """Base class for component-specific configuration handlers"""
    
    def __init__(self, component_id: str, config: Dict[str, Any], 
                 model_root: Path):
        """
        Args:
            component_id: Component identifier (e.g., 'mom6')
            config: FULL experiment configuration (hierarchical)
            model_root: Path to model installation
        """
        self.component_id = component_id
        self.full_config = config
        
        # Extract this component's config section
        self.config = config.get(component_id, {})
        
        # Also have access to experiment-level config
        self.experiment_config = config.get('experiment', {})
        self.simulation_config = config.get('simulation', {})
        
        self.model_root = model_root
        self.component_dir = model_root / "components" / self._get_component_path()
    
    def get_config(self, key_path: str, default: Any = None) -> Any:
        """
        Get a configuration value using dot notation
        
        Examples:
            self.get_config('grid.nx')  # Gets self.config['grid']['nx']
            self.get_config('physics.mixing_scheme')
        
        Args:
            key_path: Dot-separated path to config value
            default: Default value if not found
        """
        keys = key_path.split('.')
        value = self.config
        
        for key in keys:
            if isinstance(value, dict) and key in value:
                value = value[key]
            else:
                return default
        
        return value
    
    def get_global_config(self, key_path: str, default: Any = None) -> Any:
        """
        Get a value from the global configuration
        
        Examples:
            self.get_global_config('simulation.start_year')
            self.get_global_config('project.account')
        """
        keys = key_path.split('.')
        value = self.full_config
        
        for key in keys:
            if isinstance(value, dict) and key in value:
                value = value[key]
            else:
                return default
        
        return value
    
    # ... rest of abstract methods as before ...
```

## Updated MOM6 Handler

```python
# components/ocean/mom6/config_handler.py (updated)

from pathlib import Path
from typing import Dict, Any, List
import yaml

from component_interface import ComponentConfigHandler

class MOM6ConfigHandler(ComponentConfigHandler):
    """Configuration handler for MOM6 ocean model"""
    
    def _get_component_path(self) -> str:
        return "ocean/mom6"
    
    def validate_configuration(self) -> List[str]:
        """Validate MOM6 configuration"""
        errors = []
        
        # Check required sections
        if not self.config:
            errors.append("MOM6 configuration section is missing")
            return errors
        
        # Check grid configuration
        if 'grid' not in self.config:
            errors.append("MOM6 requires 'grid' configuration")
        else:
            grid_choice = self.get_config('grid.choice')
            if not grid_choice:
                errors.append("MOM6 grid.choice is required")
            elif grid_choice != 'custom':
                # Validate against catalog
                catalog = self._load_grid_catalog()
                if grid_choice not in catalog['grids']:
                    errors.append(f"Unknown MOM6 grid: {grid_choice}")
        
        # Validate timestep if specified
        dt_ocean = self.get_config('timestep.ocean')
        if dt_ocean:
            if not isinstance(dt_ocean, (int, float)) or dt_ocean <= 0:
                errors.append("MOM6 timestep.ocean must be positive number")
        
        return errors
    
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """Generate MOM6 configuration files"""
        generated = []
        
        # Get grid parameters
        grid_params = self._get_grid_parameters()
        
        # Load base template
        base_config = self._load_base_config()
        
        # Build complete MOM6 configuration
        mom6_config = self._build_mom6_config(base_config, grid_params)
        
        # Write MOM_input file
        mom_input = config_dir / "MOM_input"
        self._write_mom_input(mom_input, mom6_config)
        generated.append(mom_input)
        
        # Generate diag_table based on output configuration
        diag_table = config_dir / "diag_table"
        self._generate_diag_table(diag_table)
        generated.append(diag_table)
        
        # Save metadata
        metadata = config_dir / "mom6_metadata.yaml"
        with open(metadata, 'w') as f:
            yaml.dump({
                'component': 'mom6',
                'configuration': self.config,  # Just the MOM6 section
                'grid_parameters': grid_params,
            }, f)
        generated.append(metadata)
        
        return generated
    
    def _build_mom6_config(self, base_config: Dict, grid_params: Dict) -> Dict:
        """
        Build complete MOM6 configuration from multiple sources
        
        Merges: base defaults + grid params + user choices
        """
        config = {
            **base_config,
            **grid_params,
        }
        
        # Override with user's hierarchical config
        # Grid parameters
        if 'grid' in self.config:
            if 'nz' in self.config['grid']:
                config['NK'] = self.config['grid']['nz']
        
        # Timesteps
        if 'timestep' in self.config:
            if 'ocean' in self.config['timestep']:
                config['DT_OCEAN'] = self.config['timestep']['ocean']
            if 'thermodynamics' in self.config['timestep']:
                config['DT_THERM'] = self.config['timestep']['thermodynamics']
        
        # Physics
        if 'physics' in self.config:
            physics = self.config['physics']
            
            if 'mixing_scheme' in physics:
                scheme = physics['mixing_scheme']
                config['USE_KPP'] = (scheme == 'KPP')
                config['USE_EPBL'] = (scheme == 'EPBL')
                config['USE_GGL90'] = (scheme == 'GGL90')
            
            if 'equation_of_state' in physics:
                config['EQN_OF_STATE'] = physics['equation_of_state']
            
            if 'use_tides' in physics:
                config['TIDES'] = physics['use_tides']
        
        # Coordinate system
        if 'coordinate' in self.config:
            if 'vertical' in self.config['coordinate']:
                coord_map = {
                    'z_star': 'Z_STAR',
                    'sigma': 'SIGMA',
                    'isopycnal': 'ISOPYCNAL'
                }
                coord = self.config['coordinate']['vertical']
                config['COORD_CONFIG'] = coord_map.get(coord, 'Z_STAR')
        
        return config
    
    def get_resource_requirements(self) -> Dict[str, Any]:
        """Calculate MOM6 resource requirements"""
        grid_params = self._get_grid_parameters()
        
        layout = grid_params.get('layout', [1, 1])
        cores = layout[0] * layout[1]
        
        # Get grid size from hierarchical config
        nx = self.get_config('grid.nx', grid_params.get('NX'))
        ny = self.get_config('grid.ny', grid_params.get('NY'))
        nz = self.get_config('grid.nz', grid_params.get('NK', 50))
        
        # Memory estimate
        memory_per_core_mb = (nx * ny * nz * 8) / (cores * 1024 * 1024) * 1.5
        
        return {
            'cores': cores,
            'memory_per_core_mb': memory_per_core_mb,
            'total_memory_gb': (cores * memory_per_core_mb) / 1024,
            'layout': layout,
        }
    
    def _get_grid_parameters(self) -> Dict[str, Any]:
        """Get grid parameters from catalog or user input"""
        grid_choice = self.get_config('grid.choice')
        
        if not grid_choice:
            raise ValueError("MOM6 grid.choice is required")
        
        if grid_choice == 'custom':
            # Build from hierarchical user input
            return {
                'name': 'Custom',
                'NX': self.get_config('grid.nx', required=True),
                'NY': self.get_config('grid.ny', required=True),
                'NK': self.get_config('grid.nz', 50),
                'NIGLOBAL': self.get_config('grid.nx'),
                'NJGLOBAL': self.get_config('grid.ny'),
                'NX_HALO': 4,
                'NY_HALO': 4,
                'layout': self.get_config('layout', [1, 1]),
                'DT_OCEAN': self.get_config('timestep.ocean', 3600),
            }
        else:
            # Load from catalog
            catalog = self._load_grid_catalog()
            grid_data = catalog['grids'][grid_choice]
            
            # Catalog has flat structure, convert to hierarchical if needed
            # Or keep catalog flat and just return it
            return grid_data
    
    def _generate_diag_table(self, output_path: Path):
        """Generate MOM6 diagnostic table from output configuration"""
        
        # Get output variables from hierarchical config
        output_vars = self.get_config('output.diagnostics', [])
        output_freq = self.get_global_config('output.frequency', 'monthly')
        
        # Convert frequency
        freq_map = {
            'monthly': 'months',
            'daily': 'days',
            '6hourly': '6 hours',
            'hourly': 'hours'
        }
        mom6_freq = freq_map.get(output_freq, 'months')
        
        with open(output_path, 'w') as f:
            f.write("# MOM6 Diagnostic Table\n")
            f.write(f"# Generated from experiment configuration\n\n")
            
            f.write(f'"ocean_model", "{mom6_freq}", 1, "months", "time"\n\n')
            
            # Standard diagnostics
            for var in output_vars:
                f.write(f'"ocean_model", "{var}", "{var}", '
                       f'"ocean_{mom6_freq}", "all", "mean", "none", 2\n')
    
    def _write_mom_input(self, output_path: Path, config: Dict) -> None:
        """Write MOM_input file in Fortran namelist format"""
        with open(output_path, 'w') as f:
            f.write("! MOM6 Input Configuration\n")
            f.write(f"! Generated for grid: {config.get('name', 'unknown')}\n\n")
            
            # Grid parameters
            f.write("! === Grid ===\n")
            for key in ['NX', 'NY', 'NIGLOBAL', 'NJGLOBAL', 'NX_HALO', 'NY_HALO', 'NK']:
                if key in config:
                    f.write(f"{key} = {config[key]}\n")
            
            layout = config.get('layout', [1, 1])
            f.write(f"LAYOUT = {layout[0]}, {layout[1]}\n\n")
            
            # Coordinate
            f.write("! === Vertical Coordinate ===\n")
            f.write(f"COORD_CONFIG = \"{config.get('COORD_CONFIG', 'Z_STAR')}\"\n\n")
            
            # Timestep
            f.write("! === Time Stepping ===\n")
            f.write(f"DT_OCEAN = {config.get('DT_OCEAN', 3600)}\n")
            f.write(f"DT_THERM = {config.get('DT_THERM', 3600)}\n\n")
            
            # Physics
            f.write("! === Physics ===\n")
            f.write(f"EQN_OF_STATE = \"{config.get('EQN_OF_STATE', 'WRIGHT')}\"\n")
            
            # Mixing
            if config.get('USE_KPP', False):
                f.write("USE_KPP = True\n")
            elif config.get('USE_EPBL', False):
                f.write("USE_EPBL = True\n")
            elif config.get('USE_GGL90', False):
                f.write("USE_GGL90 = True\n")
            
            # Tides
            f.write(f"TIDES = {str(config.get('TIDES', False)).upper()}\n")
    
    def _load_grid_catalog(self) -> Dict:
        """Load MOM6 grid catalog"""
        catalog_path = self.component_dir / "mom6_grid_catalog.yaml"
        with open(catalog_path, 'r') as f:
            return yaml.safe_load(f)
    
    def _load_base_config(self) -> Dict:
        """Load base MOM6 configuration"""
        base_path = self.component_dir / "MOM_base_config.yaml"
        with open(base_path, 'r') as f:
            return yaml.safe_load(f)
```

## Updated Wizard to Generate Hierarchical Config

```python
# wizard.py (updated key methods)

class ConfigWizard:
    def __init__(self, question_dir: str = "questions",
                 registry_file: str = "registry.yaml"):
        self.question_dir = Path(question_dir)
        self.answers = {}  # Flat during collection
        self.registry_manager = RegistryManager(registry_file)
        self.default_manager = DefaultManager(self.registry_manager)
    
    def save_config(self, output_file: str):
        """Save answers as hierarchical YAML configuration"""
        
        # Convert flat answers to hierarchical structure
        hierarchical = self._build_hierarchical_config()
        
        with open(output_file, 'w') as f:
            yaml.dump(hierarchical, f, default_flow_style=False, sort_keys=False)
        
        print(f"\n✓ Configuration saved to: {output_file}")
    
    def _build_hierarchical_config(self) -> Dict[str, Any]:
        """
        Convert flat wizard answers to hierarchical structure
        
        Maps question IDs to appropriate nested locations
        """
        config = {
            'experiment': {},
            'simulation': {},
            'project': {},
            'resolution': {},
            'components': {},
            'output': {},
            'system': {},
            'paths': {},
        }
        
        # Define mapping from flat keys to hierarchical paths
        # This could also be specified in question metadata
        mappings = {
            # Experiment level
            'experiment_name': 'experiment.name',
            'experiment_description': 'experiment.description',
            'experiment_type': 'experiment.type',
            
            # Simulation
            'simulation_start_year': 'simulation.start_year',
            'simulation_end_year': 'simulation.end_year',
            'forcing_scenario': 'simulation.forcing_scenario',
            
            # Project
            'project_account': 'project.account',
            
            # Resolution (high-level hints)
            'resolution_class': 'resolution.class',
            'atmosphere_resolution': 'resolution.atmosphere',
            'ocean_resolution_hint': 'resolution.ocean_hint',
            
            # Components (which ones are active)
            'ocean_component': 'components.ocean',
            'ice_component': 'components.ice',
            
            # Output
            'output_frequency': 'output.frequency',
            'diagnostic_level': 'output.diagnostic_level',
            
            # System
            'cores_per_node': 'system.cores_per_node',
        }
        
        # Component-specific mappings
        component_mappings = {
            # MOM6
            'mom6_grid_choice': 'mom6.grid.choice',
            'mom6_vertical_coordinate': 'mom6.coordinate.vertical',
            'mom6_mixing_scheme': 'mom6.physics.mixing_scheme',
            'mom6_use_tides': 'mom6.physics.use_tides',
            'mom6_timestep': 'mom6.timestep.ocean',
            
            # CICE6
            'cice6_ice_categories': 'cice6.ice.categories',
            'cice6_snow_layers': 'cice6.snow.layers',
            
            # GEOS
            'geos_physics_package': 'geos_agcm.physics_package',
        }
        
        # Merge mappings
        all_mappings = {**mappings, **component_mappings}
        
        # Apply mappings
        for flat_key, value in self.answers.items():
            if flat_key in all_mappings:
                nested_path = all_mappings[flat_key]
                self._set_nested_value(config, nested_path, value)
            else:
                # Unmapped keys go to a fallback section
                config.setdefault('_unmapped', {})[flat_key] = value
        
        # Add atmosphere component (inferred)
        if 'components' in config and 'atmosphere' not in config['components']:
            config['components']['atmosphere'] = 'geos_agcm'
        
        # Clean up empty sections
        config = {k: v for k, v in config.items() if v}
        
        return config
    
    def _set_nested_value(self, config: Dict, path: str, value: Any):
        """
        Set a value in nested dict using dot notation
        
        Example: path='mom6.grid.choice' sets config['mom6']['grid']['choice']
        """
        keys = path.split('.')
        current = config
        
        for key in keys[:-1]:
            if key not in current:
                current[key] = {}
            current = current[key]
        
        current[keys[-1]] = value
```

## Enhanced Question Metadata

Questions can specify where their answers should go:

```yaml
# questions/mom6_questions.yaml (with hierarchy hints)

version: 1.0
question_set: "mom6_config"
component: "mom6"

questions:
  - id: mom6_grid_choice
    prompt: "MOM6 ocean grid resolution"
    type: choice
    required: true
    # NEW: specify where this goes in hierarchy
    config_path: "mom6.grid.choice"
    catalog: "mom6_grid_catalog.yaml"
    catalog_key: "grids"
  
  - id: mom6_vertical_coordinate
    prompt: "Vertical coordinate system"
    type: choice
    required: false
    config_path: "mom6.coordinate.vertical"
    default: "z_star"
    options:
      - value: "z_star"
        label: "Z* (quasi-Eulerian) - Standard choice"
      - value: "sigma"
        label: "Sigma (terrain-following)"
  
  - id: mom6_mixing_scheme
    prompt: "Vertical mixing parameterization"
    type: choice
    required: false
    config_path: "mom6.physics.mixing_scheme"
    default: "KPP"
    options:
      - value: "KPP"
        label: "KPP - K-Profile Parameterization (recommended)"
      - value: "EPBL"
        label: "EPBL - Energetic PBL"
  
  - id: mom6_use_tides
    prompt: "Include tidal forcing?"
    type: confirm
    required: false
    config_path: "mom6.physics.use_tides"
    default: false
```

## Benefits of Hierarchical Structure

✅ **Cleaner namespacing** - `mom6.grid.choice` instead of `mom6_grid_choice`  
✅ **Natural grouping** - Related parameters grouped together  
✅ **Easier to navigate** - Clear structure in YAML files  
✅ **Component isolation** - Each component's config is self-contained  
✅ **Inheritance potential** - Can reference other sections (e.g., `cice6.grid.inherit_from: mom6`)  
✅ **Better for tools** - YAML editors, validators work better with hierarchy  
✅ **Dot notation access** - `self.get_config('grid.nx')` is intuitive  

This is much better! Thanks for catching that.


**User**
Now, when running the executable, each component currently expect to find a config file that only contains its own parameters.     So the mom6 subdictionary above should ultimately end up in an experiment file called something like `mom6.yaml`.


**ChatGSFC**
Exactly! So we need to **extract** each component's subdictionary from the hierarchical experiment config and write it as a separate file. Let me show you how this works.

## Component Config Extraction

### Updated Component Handler

```python
# component_interface.py (add extraction method)

from abc import ABC, abstractmethod
from typing import Dict, Any, List, Optional
from pathlib import Path
import yaml

class ComponentConfigHandler(ABC):
    """Base class for component-specific configuration handlers"""
    
    def __init__(self, component_id: str, config: Dict[str, Any], 
                 model_root: Path):
        self.component_id = component_id
        self.full_config = config
        
        # Extract this component's config section
        self.config = config.get(component_id, {})
        
        # Also have access to other sections
        self.experiment_config = config.get('experiment', {})
        self.simulation_config = config.get('simulation', {})
        
        self.model_root = model_root
        self.component_dir = model_root / "components" / self._get_component_path()
    
    # ... previous methods ...
    
    def write_component_config(self, config_dir: Path) -> Path:
        """
        Write component's configuration as standalone YAML file
        
        This extracts the component's section from the hierarchical
        experiment config and writes it as a separate file that the
        component executable can read.
        
        Returns:
            Path to written config file
        """
        config_file = config_dir / f"{self.component_id}.yaml"
        
        # Get the component's configuration section
        component_config = self._prepare_component_config()
        
        with open(config_file, 'w') as f:
            f.write(f"# {self.component_id.upper()} Configuration\n")
            f.write(f"# Extracted from experiment configuration\n")
            f.write(f"# Component: {self.component_id}\n\n")
            yaml.dump(component_config, f, default_flow_style=False, sort_keys=False)
        
        return config_file
    
    def _prepare_component_config(self) -> Dict[str, Any]:
        """
        Prepare component configuration for writing
        
        Default implementation just returns the component's section,
        but subclasses can override to add computed values, resolve
        references, etc.
        
        Returns:
            Configuration dict ready to write
        """
        return self.config.copy()
    
    @abstractmethod
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """
        Generate ALL configuration files for this component
        
        This should:
        1. Call write_component_config() to write component.yaml
        2. Generate any component-specific formats (namelists, etc.)
        3. Return list of all generated files
        """
        pass
```

### MOM6 Handler Implementation

```python
# components/ocean/mom6/config_handler.py

from pathlib import Path
from typing import Dict, Any, List
import yaml

from component_interface import ComponentConfigHandler

class MOM6ConfigHandler(ComponentConfigHandler):
    """Configuration handler for MOM6 ocean model"""
    
    def _get_component_path(self) -> str:
        return "ocean/mom6"
    
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """Generate all MOM6 configuration files"""
        generated = []
        
        # 1. Write component YAML config (for model to read)
        mom6_yaml = self.write_component_config(config_dir)
        generated.append(mom6_yaml)
        print(f"    ✓ {mom6_yaml.name} (component config)")
        
        # 2. Generate MOM_input (Fortran namelist format)
        #    This is for backward compatibility or specific MOM6 requirements
        mom_input = self._generate_mom_input(config_dir)
        generated.append(mom_input)
        print(f"    ✓ {mom_input.name} (Fortran namelist)")
        
        # 3. Generate diagnostic table
        diag_table = self._generate_diag_table(config_dir)
        generated.append(diag_table)
        print(f"    ✓ {diag_table.name}")
        
        # 4. Generate data table
        data_table = self._generate_data_table(config_dir)
        generated.append(data_table)
        print(f"    ✓ {data_table.name}")
        
        # 5. Save metadata (for debugging/provenance)
        metadata = self._write_metadata(config_dir)
        generated.append(metadata)
        print(f"    ✓ {metadata.name} (metadata)")
        
        return generated
    
    def _prepare_component_config(self) -> Dict[str, Any]:
        """
        Prepare MOM6 configuration with any computed/resolved values
        """
        config = self.config.copy()
        
        # Get grid parameters from catalog if needed
        if 'grid' in config and config['grid'].get('choice'):
            grid_choice = config['grid']['choice']
            
            if grid_choice != 'custom':
                # Merge catalog parameters into grid section
                catalog = self._load_grid_catalog()
                grid_params = catalog['grids'][grid_choice]
                
                # Add catalog parameters to grid section
                config['grid'].update({
                    'nx': grid_params['NX'],
                    'ny': grid_params['NY'],
                    'nz': grid_params.get('NK', 50),
                    'layout': grid_params['layout'],
                    'catalog_name': grid_params['name'],
                })
        
        # Add simulation period from experiment config
        config['simulation'] = {
            'start_year': self.get_global_config('simulation.start_year'),
            'end_year': self.get_global_config('simulation.end_year'),
            'calendar': self.get_global_config('simulation.calendar', 'gregorian'),
        }
        
        # Add any cross-component dependencies
        # For example, coupling timestep might come from coupler config
        
        return config
    
    def _generate_mom_input(self, config_dir: Path) -> Path:
        """
        Generate MOM_input file in Fortran namelist format
        
        This converts from the hierarchical YAML structure to
        MOM6's traditional Fortran namelist format.
        """
        output_path = config_dir / "MOM_input"
        
        # Get grid parameters
        grid = self.config.get('grid', {})
        nx = grid.get('nx')
        ny = grid.get('ny')
        nz = grid.get('nz', 50)
        layout = grid.get('layout', [1, 1])
        
        # Get timestep
        timestep = self.config.get('timestep', {})
        dt_ocean = timestep.get('ocean', 3600)
        dt_therm = timestep.get('thermodynamics', dt_ocean)
        
        # Get physics
        physics = self.config.get('physics', {})
        mixing_scheme = physics.get('mixing_scheme', 'KPP')
        eos = physics.get('equation_of_state', 'WRIGHT')
        use_tides = physics.get('use_tides', False)
        
        # Get coordinate
        coordinate = self.config.get('coordinate', {})
        vertical_coord = coordinate.get('vertical', 'z_star')
        
        # Map to MOM6 format
        coord_map = {
            'z_star': 'Z_STAR',
            'sigma': 'SIGMA',
            'isopycnal': 'ISOPYCNAL'
        }
        
        with open(output_path, 'w') as f:
            f.write("! MOM6 Input Configuration\n")
            f.write(f"! Generated from mom6.yaml hierarchical configuration\n")
            f.write(f"! Experiment: {self.get_global_config('experiment.name')}\n")
            f.write("!\n\n")
            
            # Grid
            f.write("! === Grid Configuration ===\n")
            f.write(f"NX = {nx}\n")
            f.write(f"NY = {ny}\n")
            f.write(f"NIGLOBAL = {nx}\n")
            f.write(f"NJGLOBAL = {ny}\n")
            f.write(f"NK = {nz}\n")
            f.write(f"NX_HALO = 4\n")
            f.write(f"NY_HALO = 4\n")
            f.write(f"LAYOUT = {layout[0]}, {layout[1]}\n")
            f.write(f"IO_LAYOUT = 1, 1\n\n")
            
            # Coordinate
            f.write("! === Vertical Coordinate ===\n")
            f.write(f"COORD_CONFIG = \"{coord_map.get(vertical_coord, 'Z_STAR')}\"\n\n")
            
            # Time
            f.write("! === Time Stepping ===\n")
            f.write(f"DT_OCEAN = {dt_ocean}\n")
            f.write(f"DT_THERM = {dt_therm}\n")
            f.write(f"DIABATIC_FIRST = True\n\n")
            
            # Physics
            f.write("! === Physics ===\n")
            f.write(f"EQN_OF_STATE = \"{eos}\"\n\n")
            
            # Mixing
            f.write("! === Mixing ===\n")
            if mixing_scheme == 'KPP':
                f.write("USE_KPP = True\n")
            elif mixing_scheme == 'EPBL':
                f.write("USE_EPBL = True\n")
            elif mixing_scheme == 'GGL90':
                f.write("USE_GGL90 = True\n")
            f.write("\n")
            
            # Tides
            f.write("! === Forcing ===\n")
            f.write(f"TIDES = {str(use_tides).upper()}\n")
            f.write("\n")
            
            # Boundary conditions
            f.write("! === Boundary Conditions ===\n")
            f.write("INPUTDIR = \"INPUT\"\n")
            f.write("TOPO_FILE = \"ocean_topog.nc\"\n")
            f.write("TOPO_CONFIG = \"file\"\n")
        
        return output_path
    
    def _generate_diag_table(self, config_dir: Path) -> Path:
        """Generate MOM6 diagnostic table"""
        output_path = config_dir / "diag_table"
        
        # Get output configuration
        output_vars = self.config.get('output', {}).get('diagnostics', [])
        
        # Get global output frequency
        global_output = self.get_global_config('output', {})
        output_freq = global_output.get('frequency', 'monthly')
        
        # Convert frequency
        freq_map = {
            'monthly': ('months', 1),
            'daily': ('days', 1),
            '6hourly': ('hours', 6),
            'hourly': ('hours', 1),
        }
        freq_unit, freq_n = freq_map.get(output_freq, ('months', 1))
        
        with open(output_path, 'w') as f:
            f.write("# MOM6 Diagnostic Table\n")
            f.write(f"# Generated from mom6.yaml configuration\n\n")
            
            # Header
            exp_name = self.get_global_config('experiment.name', 'experiment')
            f.write(f'"{exp_name}"\n')
            f.write(f'{self.get_global_config("simulation.start_year", 1850)} 1 1 0 0 0\n\n')
            
            # Define file
            f.write(f'"ocean_{freq_unit}", {freq_n}, "{freq_unit}", 1, "days", "time"\n\n')
            
            # Output variables
            for var in output_vars:
                f.write(f'"ocean_model", "{var}", "{var}", '
                       f'"ocean_{freq_unit}", "all", "mean", "none", 2\n')
        
        return output_path
    
    def _generate_data_table(self, config_dir: Path) -> Path:
        """Generate MOM6 data table (for reading forcing files)"""
        output_path = config_dir / "data_table"
        
        with open(output_path, 'w') as f:
            f.write("# MOM6 Data Table\n")
            f.write("# Generated from configuration\n\n")
            
            # Example: Surface forcing from coupler
            f.write('"ATM", "t_bot",  "t_bot",  "./INPUT/forcing.nc", "bilinear", 1.0\n')
            f.write('"ATM", "q_bot",  "q_bot",  "./INPUT/forcing.nc", "bilinear", 1.0\n')
        
        return output_path
    
    def _write_metadata(self, config_dir: Path) -> Path:
        """Write metadata about MOM6 configuration"""
        metadata_path = config_dir / "mom6_metadata.yaml"
        
        metadata = {
            'component': 'mom6',
            'component_type': 'ocean',
            'generated_from': 'hierarchical experiment configuration',
            'grid': self.config.get('grid', {}),
            'resource_requirements': self.get_resource_requirements(),
        }
        
        with open(metadata_path, 'w') as f:
            yaml.dump(metadata, f, default_flow_style=False)
        
        return metadata_path
    
    # ... other methods ...
```

## Generated Files

After running `make_experiment.py`, the experiment directory contains:

```
coupled_historical_test_001/
├── config/
│   ├── experiment_metadata.yaml      # Full hierarchical config
│   │
│   ├── mom6.yaml                     # ← MOM6's standalone config
│   ├── MOM_input                     # ← Fortran namelist (legacy/compat)
│   ├── diag_table                    # ← Generated from mom6.yaml
│   ├── data_table                    # ← Generated from mom6.yaml
│   ├── mom6_metadata.yaml           # ← Provenance info
│   │
│   ├── cice6.yaml                    # ← CICE6's standalone config
│   ├── ice_in                        # ← Fortran namelist
│   ├── cice6_metadata.yaml          # ← Provenance info
│   │
│   ├── geos_agcm.yaml               # ← GEOS's standalone config
│   ├── AGCM.rc                       # ← Resource file format
│   ├── CAP.rc                        # ← Generated from geos_agcm.yaml
│   └── HISTORY.rc                    # ← Generated from geos_agcm.yaml
```

### Contents of `mom6.yaml` (standalone)

```yaml
# MOM6 Configuration
# Extracted from experiment configuration
# Component: mom6

# Grid configuration
grid:
  choice: 1deg
  nx: 360
  ny: 200
  nz: 50
  layout: [18, 10]
  catalog_name: "1 degree Mercator"

# Coordinate system
coordinate:
  vertical: z_star

# Physics configuration
physics:
  mixing_scheme: KPP
  equation_of_state: WRIGHT
  use_tides: false

# Time stepping
timestep:
  ocean: 3600
  thermodynamics: 3600

# Output diagnostics
output:
  diagnostics:
    - SST
    - SSS
    - SSH
    - TEMP
    - SALT

# Simulation period (from experiment config)
simulation:
  start_year: 1850
  end_year: 2014
  calendar: gregorian
```

### Contents of `cice6.yaml` (standalone)

```yaml
# CICE6 Configuration
# Extracted from experiment configuration
# Component: cice6

# Grid configuration
grid:
  inherit_from: mom6
  # Resolved values:
  nx: 360
  ny: 200

# Ice configuration
ice:
  categories: 5
  thickness_distribution: lipscomb2001

# Snow configuration
snow:
  layers: 1

# Physics
physics:
  thermodynamics: mushy_layer
  dynamics: evp

# Output
output:
  frequency: monthly
  variables:
    - aice
    - hi
    - hs

# Simulation period
simulation:
  start_year: 1850
  end_year: 2014
  calendar: gregorian
```

## How Components Read Their Config

### MOM6 Initialization (in model code)

```fortran
! In MOM6 initialization code
subroutine MOM_initialize(...)
  use yaml_parser  ! Hypothetical YAML parser
  
  character(len=256) :: config_file
  type(yaml_node) :: config
  
  ! MOM6 expects to find mom6.yaml in current directory or INPUT/
  config_file = 'mom6.yaml'
  if (.not. file_exists(config_file)) then
    config_file = 'INPUT/mom6.yaml'
  endif
  
  ! Parse YAML configuration
  call yaml_parse(config_file, config)
  
  ! Read grid parameters
  call get_yaml_value(config, 'grid/nx', nx)
  call get_yaml_value(config, 'grid/ny', ny)
  call get_yaml_value(config, 'grid/nz', nz)
  
  ! Read physics parameters
  call get_yaml_value(config, 'physics/mixing_scheme', mixing_scheme)
  
  ! ... rest of initialization ...
  
end subroutine
```

### Alternative: Component Reads Multiple Files

If a component can't read YAML directly, it reads the generated namelists:

```fortran
! MOM6 can still read traditional MOM_input
subroutine MOM_initialize(...)
  
  ! Read traditional Fortran namelist
  open(unit=10, file='MOM_input', status='old')
  read(10, nml=mom_grid_nml)
  read(10, nml=mom_physics_nml)
  close(10)
  
end subroutine
```

## Running the Model

The model executable can be configured to look for component configs:

```bash
#!/bin/bash
# run_model.sh

cd $EXPERIMENT_DIR

# Set up paths so components find their configs
export MOM6_CONFIG=$EXPERIMENT_DIR/config/mom6.yaml
export CICE6_CONFIG=$EXPERIMENT_DIR/config/cice6.yaml
export GEOS_CONFIG=$EXPERIMENT_DIR/config/geos_agcm.yaml

# Or use INPUT directory convention
ln -sf config/mom6.yaml INPUT/
ln -sf config/cice6.yaml INPUT/
ln -sf config/geos_agcm.yaml INPUT/

# Run the model
mpirun -np $TOTAL_CORES ./model.exe
```

## Benefits of This Approach

✅ **Clean separation**: Hierarchical in experiment config, flat per-component  
✅ **Component autonomy**: Each component gets exactly what it needs  
✅ **Multiple formats**: Can generate both YAML and legacy formats  
✅ **Backward compatible**: Old namelists still work  
✅ **Forward compatible**: New components can use YAML directly  
✅ **Traceable**: Metadata shows where each value came from  
✅ **Flexible**: Components can read YAML or generated namelists  

## Optional: Config File Naming Convention

You could also support different naming conventions:

```python
def write_component_config(self, config_dir: Path) -> Path:
    """Write component config with flexible naming"""
    
    # Different components might expect different names
    config_names = {
        'mom6': 'mom6.yaml',        # or 'MOM6_config.yaml'
        'cice6': 'cice6.yaml',      # or 'ice_in.yaml'
        'geos_agcm': 'geos.yaml',   # or 'AGCM_config.yaml'
    }
    
    filename = config_names.get(self.component_id, f"{self.component_id}.yaml")
    config_file = config_dir / filename
    
    # ... write config ...
    
    return config_file
```

Does this approach work for your model components' expectations?


**User**
I see.   I had not consider such duplication of information.   Sort of one LotR yaml file to rule them all and pieces for the executable.


**ChatGSFC**
Exactly! One master config to rule them all, and component configs to bind them. 😄

But you raise a good point - there is duplication, and we should think carefully about this. Let me explore the tradeoffs:

## Strategies for Managing the Split

### Strategy 1: Master Config Only (No Duplication)

The executable reads the master hierarchical config and each component extracts its section at runtime:

```bash
# run_model.sh
export ESM_CONFIG=$EXPERIMENT_DIR/config/experiment_config.yaml

# Model executable reads the master config
mpirun -np $CORES ./model.exe --config $ESM_CONFIG
```

```fortran
! In model initialization
subroutine initialize_model()
  use yaml_parser
  
  ! All components read the same master config
  call yaml_parse(ESM_CONFIG, master_config)
  
  ! Each component extracts its section
  call mom6_init(master_config%get('mom6'))
  call cice6_init(master_config%get('cice6'))
  call geos_init(master_config%get('geos_agcm'))
  
end subroutine
```

**Pros:**
- Single source of truth
- No duplication
- Easy to see entire configuration
- Atomic updates (change one file)

**Cons:**
- Components must understand hierarchical structure
- Tightly couples component to master config format
- Harder to test components in isolation
- Requires all components to use compatible YAML parser

### Strategy 2: Extract on Demand (Lazy Approach)

Don't write component configs during setup - extract them only when needed:

```python
# make_experiment.py - DON'T extract during setup
def generate_component_configs(self):
    """Just write the master config"""
    
    config_dir = self.exp_dir / "config"
    
    # Write master config
    master_config = config_dir / "experiment_config.yaml"
    with open(master_config, 'w') as f:
        yaml.dump(self.full_config, f)
    
    # Generate legacy formats (namelists, RC files) if needed
    for comp_id, handler in self.handlers.items():
        handler.generate_legacy_formats(config_dir)
```

Then extract at runtime:

```bash
# run_model.sh

# Extract component configs right before running
python $MODEL_ROOT/scripts/extract_component_configs.py \
    --master config/experiment_config.yaml \
    --output-dir config/

# Now run
mpirun -np $CORES ./model.exe
```

**Pros:**
- Master config is authoritative
- Can regenerate component configs if master changes
- Clear which is source of truth

**Cons:**
- Extra runtime step
- Still have duplication (temporarily)

### Strategy 3: Component Configs ARE the Source (Distributed Authority)

Flip it around - no master config, just component configs:

```yaml
# config/mom6.yaml
grid:
  choice: 1deg
  nx: 360
  ny: 200
# ...

# config/cice6.yaml
grid:
  inherit_from: ../mom6.yaml#grid
  # or explicitly repeated
# ...

# config/coupling.yaml
components:
  ocean: mom6
  ice: cice6
  atmosphere: geos_agcm
```

**Pros:**
- No duplication
- Components fully independent
- Existing components don't need changes

**Cons:**
- No single view of experiment
- Cross-component consistency harder
- Need explicit mechanism for shared parameters
- Harder to track provenance

### Strategy 4: Hybrid - Master + Extracted (Your Current Approach)

Keep both, but be smart about when/how they're used:

```
config/
├── experiment_config.yaml     # Master - source of truth
├── mom6.yaml                  # Extracted - for runtime
├── cice6.yaml                 # Extracted - for runtime
└── geos_agcm.yaml            # Extracted - for runtime
```

Make it clear which is authoritative:

```yaml
# mom6.yaml (extracted)
# ⚠️  WARNING: This file was auto-generated from experiment_config.yaml
# ⚠️  DO NOT EDIT - Changes will be lost!
# ⚠️  To modify: Edit experiment_config.yaml and run:
# ⚠️      python $MODEL_ROOT/scripts/update_configs.py

_metadata:
  generated_from: experiment_config.yaml
  generated_at: "2026-01-10T14:45:23"
  do_not_edit: true

grid:
  choice: 1deg
  nx: 360
  ny: 200
# ...
```

## My Recommendation: Strategy 4 with Helper Script

Keep both, but provide tooling to manage the relationship:

```python
#!/usr/bin/env python3
# scripts/update_component_configs.py
"""
Regenerate component configs from master experiment config

Use this when you've manually edited experiment_config.yaml
"""

import yaml
from pathlib import Path
import argparse
from datetime import datetime

def update_component_configs(exp_dir: Path):
    """Extract component configs from master config"""
    
    config_dir = exp_dir / "config"
    master_config_file = config_dir / "experiment_config.yaml"
    
    # Load master
    with open(master_config_file, 'r') as f:
        master = yaml.safe_load(f)
    
    # Determine active components
    components = master.get('components', {})
    
    # Extract each component's section
    for comp_type, comp_id in components.items():
        if comp_id in master and comp_id != 'none':
            component_config_file = config_dir / f"{comp_id}.yaml"
            
            # Extract component section
            component_config = {
                '_metadata': {
                    'generated_from': 'experiment_config.yaml',
                    'generated_at': datetime.now().isoformat(),
                    'do_not_edit': True,
                    'warning': 'This file is auto-generated. Edit experiment_config.yaml instead.',
                },
                **master[comp_id]
            }
            
            # Write
            with open(component_config_file, 'w') as f:
                yaml.dump(component_config, f, default_flow_style=False, sort_keys=False)
            
            print(f"✓ Updated {component_config_file}")

def main():
    parser = argparse.ArgumentParser(
        description='Update component configs from master experiment config')
    parser.add_argument('exp_dir', type=Path,
                       help='Experiment directory')
    parser.add_argument('--verify', action='store_true',
                       help='Verify component configs match master')
    
    args = parser.parse_args()
    
    if args.verify:
        verify_component_configs(args.exp_dir)
    else:
        update_component_configs(args.exp_dir)

if __name__ == '__main__':
    main()
```

### Workflow for Scientists

```bash
# Initial setup - creates both master and component configs
$ python make_experiment.py my_config.yaml

# Scientist wants to change MOM6 timestep
$ cd experiments/my_experiment/config
$ vi experiment_config.yaml
# Edit: mom6.timestep.ocean: 1800

# Regenerate component configs from master
$ python $MODEL_ROOT/scripts/update_component_configs.py .

# Or make it automatic in run script
$ ./scripts/run_model.sh  # checks and updates if needed
```

### Smart Run Script

```bash
#!/bin/bash
# scripts/run_model.sh

set -e

cd $EXPERIMENT_DIR

# Check if component configs are in sync with master
echo "Checking configuration consistency..."

MASTER_CONFIG="config/experiment_config.yaml"
MASTER_MTIME=$(stat -c %Y $MASTER_CONFIG)

NEEDS_UPDATE=0

for CONFIG in config/mom6.yaml config/cice6.yaml config/geos_agcm.yaml; do
    if [ -f "$CONFIG" ]; then
        CONFIG_MTIME=$(stat -c %Y $CONFIG)
        if [ $MASTER_MTIME -gt $CONFIG_MTIME ]; then
            echo "  ⚠️  $CONFIG is older than master config"
            NEEDS_UPDATE=1
        fi
    else
        echo "  ⚠️  $CONFIG not found"
        NEEDS_UPDATE=1
    fi
done

if [ $NEEDS_UPDATE -eq 1 ]; then
    echo "Regenerating component configs from master..."
    python $MODEL_ROOT/scripts/update_component_configs.py $EXPERIMENT_DIR
    echo "✓ Configs updated"
fi

# Verify no manual edits to generated files
python $MODEL_ROOT/scripts/verify_configs.py $EXPERIMENT_DIR

# Now run
echo "Starting model..."
mpirun -np $SLURM_NTASKS ./model.exe
```

## Alternative: Symlinks for True Single Source

If you want truly zero duplication, use symlinks with wrapper scripts:

```bash
# During experiment setup
cd $EXPERIMENT_DIR/config

# Create master config
cat > experiment_config.yaml << EOF
mom6:
  grid:
    choice: 1deg
  # ...
cice6:
  # ...
EOF

# Components read via wrapper that extracts their section
ln -s experiment_config.yaml mom6_master.yaml

# Create extraction wrapper
cat > mom6.yaml << 'EOF'
#!/usr/bin/env python3
# This is not a YAML file - it's a wrapper!
import yaml, sys
with open('experiment_config.yaml') as f:
    config = yaml.safe_load(f)
yaml.dump(config['mom6'], sys.stdout)
EOF
chmod +x mom6.yaml
```

Then MOM6 reads:

```bash
# Model reads via process substitution
mpirun -np $CORES ./mom6.exe --config <(./config/mom6.yaml)
```

But this is getting too clever!

## What I'd Actually Recommend

**Use Strategy 4 (Hybrid) with these principles:**

1. **Master config is truth** - `experiment_config.yaml` is authoritative
2. **Component configs are cache** - Generated files for component convenience
3. **Tooling manages sync** - Scripts keep them in sync
4. **Clear warnings** - Generated files have big warning headers
5. **Runtime checks** - Run script verifies consistency

**Decision tree for scientists:**

```
Want to change something?
  ├─ Is it a single parameter?
  │   └─ Edit experiment_config.yaml → run update_component_configs.py
  │
  ├─ Need to test component in isolation?
  │   └─ Edit component.yaml directly (it's a cache, will be overwritten)
  │
  └─ Making permanent changes?
      └─ Edit experiment_config.yaml (source of truth)
```

The duplication is worth it because:
- ✅ Components stay independent (don't need to know about master format)
- ✅ Components can be tested in isolation
- ✅ Legacy components work without modification
- ✅ Master config remains human-readable and editable
- ✅ Clear audit trail (metadata in each file)

Does this philosophical approach work for you, or would you prefer a different strategy?


**User**
Are there extant models that have done a good scripting job that I can look at for a reference?


**ChatGSFC**
Great question! Let me survey what's out there:

## Models with Notable Scripting Systems

### 1. **CESM (Community Earth System Model)** - The Gold Standard

**Location**: https://github.com/ESCOMP/CESM

**What they do well:**
- `create_newcase` script creates experiments from templates
- XML-based configuration (using `xmlchange` commands)
- Component sets defined in `config_compsets.xml`
- Grid catalogs in `config_grids.xml`
- Clear separation: build vs. runtime configuration

**Example workflow:**
```bash
./create_newcase --case ~/cases/test1 --compset B1850 --res f09_g17
cd ~/cases/test1
./xmlchange STOP_N=10
./case.setup
./case.build
./case.submit
```

**Configuration structure:**
```xml
<!-- env_run.xml -->
<entry id="STOP_OPTION" value="nmonths"/>
<entry id="STOP_N" value="12"/>

<!-- env_mach_pes.xml -->
<entry id="NTASKS_ATM" value="384"/>
<entry id="NTASKS_OCN" value="180"/>
```

**What you can learn:**
- Component registry concept (`config_component.xml`)
- Compset (component set) approach - pre-validated combinations
- Use of XML for hierarchical config (though YAML is more modern)
- Separation of machine config vs. experiment config
- Scripts in `cime/scripts/` are component-agnostic

**Relevant files to look at:**
```
cime/scripts/create_newcase
cime/scripts/lib/CIME/case/case.py
cime/config/cesm/config_compsets.xml
```

**Pros**: Very mature, handles complex coupled configurations
**Cons**: XML can be verbose, steep learning curve

### 2. **E3SM (Energy Exascale Earth System Model)**

**Location**: https://github.com/E3SM-Project/E3SM

Fork of CESM with improvements:

**What they do better:**
- Python-based case setup (more accessible than CESM)
- Better handling of parameter studies
- `create_test` for automated testing

**Example:**
```python
# In E3SM's case management
from CIME.case import Case

case = Case('/path/to/case')
case.set_value('STOP_N', 10)
case.set_value('NTASKS_ATM', 384)
case.flush()
```

**What you can learn:**
- Python API for case manipulation
- Test suite infrastructure
- How to handle complex PE layouts

### 3. **MPAS (Model for Prediction Across Scales)**

**Location**: https://github.com/MPAS-Dev

**What they do well:**
- Component independence - ocean, atmosphere, sea ice are separate
- XML namelists with streaming I/O configuration
- Registry approach for variables and configurations

**Configuration:**
```xml
<!-- namelist.atmosphere -->
<nml_record name="model_config">
    <nml_option name="config_dt" type="real" default="450.0"/>
    <nml_option name="config_start_time" type="character"/>
</nml_record>
```

**What you can learn:**
- Registry system for managing options
- Clean component separation
- Stream-based output configuration

### 4. **MOM6 (Modular Ocean Model 6)** - Relevant since you mentioned it!

**Location**: https://github.com/NOAA-GFDL/MOM6

**What they do:**
- Parameter files with overrides (`MOM_input`, `MOM_override`)
- Python tools in `tools/analysis/`
- Experiments via `MOM6-examples`

**Configuration approach:**
```
MOM_input             # Base configuration
MOM_override          # User overrides
MOM_parameter_doc.all # Complete parameter documentation
```

**What you can learn:**
- Override pattern (base + override)
- Comprehensive parameter documentation
- How ocean component handles grids

**Tools to look at:**
```
MOM6-examples/tools/python/
```

### 5. **FRE-NCtools** (GFDL's Production Tools)

**Location**: https://github.com/NOAA-GFDL/FRE-NCtools

GFDL's (Geophysical Fluid Dynamics Lab) production workflow tools

**What they provide:**
- Grid generation tools
- IC/BC preprocessing
- Production workflow management

**Not really user-facing, but shows production-level approach**

### 6. **Cylc Workflow Engine** (Used by UM, LFRic)

**Location**: https://cylc.github.io/

Used by UK Met Office for complex workflows

**Configuration:**
```python
# suite.rc (cylc 7) or flow.cylc (cylc 8)
[scheduling]
    [[graph]]
        R1 = """
            setup => run_model => postprocess => archive
        """
```

**What you can learn:**
- Workflow DAG management
- Dependency handling
- Automated retries and error handling

**Pros**: Extremely powerful for complex workflows
**Cons**: Heavy dependency, might be overkill

### 7. **ESMValTool** (Not a model, but relevant)

**Location**: https://github.com/ESMValGroup/ESMValTool

For model evaluation and diagnostics

**Configuration approach:**
```yaml
# recipe_example.yml
diagnostics:
  diagnostic_name:
    variables:
      tas:
        preprocessor: annual_mean
        project: CMIP6
        exp: historical
```

**What you can learn:**
- YAML-based hierarchical configuration
- Recipe concept (like your wizard questions)
- Community-contributed diagnostics

### 8. **Unified Model (UM)** Rose/Cylc System

**Used by**: UK Met Office, various CMIP6 models

**What they use:**
- **Rose**: Configuration management (Python-based)
- **Cylc**: Workflow orchestration
- **FCM**: Version control for Fortran

**Configuration:**
```
# Rose configuration
[namelist:run_model]
timestep=1800
output_freq='monthly'
```

**What you can learn:**
- Professional production workflow
- Configuration validation
- GUI for configuration (Rose edit)

**Pros**: Very professional, production-tested
**Cons**: Complex setup, UK Met Office specific in places

---

## My Recommendations for You

### **Must Look At:**

1. **CESM/E3SM's CIME infrastructure**
   - `cime/scripts/create_newcase`
   - `cime/config/cesm/config_compsets.xml`
   - `cime/scripts/lib/CIME/case/case.py`
   
   This is the most mature, most similar to what you're building.

2. **MOM6-examples**
   - See how they handle different configurations
   - Parameter override pattern
   - https://github.com/NOAA-GFDL/MOM6-examples

### **Good Ideas to Steal:**

From **CESM/CIME**:
- Compset concept (pre-validated component combinations)
- Component registry
- Machine-specific configuration separation
- PE layout specification

From **E3SM**:
- Python API approach
- Parameter study capabilities

From **MOM6**:
- Override pattern (base + override files)
- Comprehensive parameter documentation

From **ESMValTool**:
- YAML hierarchical configuration (modern approach)
- Recipe concept

### **What to Avoid:**

- ❌ CESM's XML verbosity (use YAML instead)
- ❌ Too much abstraction (CESM can be hard to learn)
- ❌ Tight coupling to specific batch systems
- ❌ GUI-required workflows (command-line should be sufficient)

---

## Specific Files to Read

### CESM CIME (Most Relevant)

```bash
git clone https://github.com/ESCOMP/CESM
cd cesm/cime

# Component registry
cat config/cesm/config_components.xml

# Compsets (pre-validated configurations)
cat config/cesm/config_compsets.xml

# Grid catalog
cat config/cesm/config_grids.xml

# Case creation script
cat scripts/create_newcase

# Case class (Python API)
cat scripts/lib/CIME/case/case.py

# Component interface
cat scripts/lib/CIME/XML/component.py
```

### Key Concepts from CESM

**1. Component Sets (Compsets):**
```xml
<compset>
  <alias>B1850</alias>
  <lname>1850_CAM60_CLM50%BGC-CROP_CICE_POP2%ECO_MOSART_CISM2%NOEVOLVE_WW3_BGC%BDRD</lname>
  <science_support_grid>f09_g17</science_support_grid>
</compset>
```

This is like your "validated_configurations" in the registry!

**2. Component Definition:**
```xml
<component name="ocn">
  <desc>Ocean component</desc>
  <models>
    <model name="pop">
      <desc>Parallel Ocean Program</desc>
      <config_component>$SRCROOT/components/pop/cime_config</config_component>
    </model>
    <model name="mom6">
      <desc>Modular Ocean Model 6</desc>
      <config_component>$SRCROOT/components/mom/cime_config</config_component>
    </model>
  </models>
</component>
```

**3. Grid Specification:**
```xml
<grid alias="f09_g17">
  <domain name="atm">0.9x1.25</domain>
  <domain name="ocn">gx1v7</domain>
  <domain name="lnd">0.9x1.25</domain>
</grid>
```

---

## Code Examples You Can Adapt

### From CIME - Generic Component Handling:

```python
# CIME/case/case.py (simplified)
class Case:
    def __init__(self, case_root):
        self._case_root = case_root
        self._components = []
        
        # Discover active components
        for comp_class in ['ATM', 'OCN', 'ICE', 'LND']:
            comp_name = self.get_value(comp_class)
            if comp_name != 'stub':
                self._components.append(comp_name)
    
    def setup_component_config(self):
        """Generate config for each component"""
        for comp in self._components:
            # Load component's config handler
            comp_config = ComponentConfig(comp)
            comp_config.write_namelist(self._case_root)
```

This is basically what you're doing with your ComponentManager!

### From CIME - PE Layout:

```python
# How CIME handles resource allocation
class PES:
    def __init__(self):
        self.ntasks = {}
        self.nthrds = {}
        
    def set_component_pes(self, component, ntasks, nthrds):
        self.ntasks[component] = ntasks
        self.nthrds[component] = nthrds
    
    def get_total_pes(self):
        return sum(self.ntasks.values())
```

---

## Summary: Best Practices from Existing Models

1. **Component Registry** (CESM) - You're already doing this! ✓
2. **Validated Configurations** (CESM compsets) - You have this! ✓
3. **Grid Catalogs** (CESM) - You have this! ✓
4. **Python API** (E3SM) - You're building this! ✓
5. **YAML configs** (ESMValTool) - You chose this! ✓
6. **Override pattern** (MOM6) - Consider adding
7. **Parameter documentation** (MOM6) - Important to add
8. **Component independence** (MPAS) - You have this! ✓

**You're actually on the right track!** Your design is very similar to CIME but more modern (YAML vs XML).

Want me to dive deeper into any particular aspect of CESM/CIME or another model's approach?


**User**
If I provide a legacy system based on csh consisting of a monolithic setup script (called gcm_setup) and a run script template (called gcm_run.j),  could you attempt to extract concrete details and fit them into the strategy we have outlined?


**ChatGSFC**
Absolutely! I'd be happy to analyze your legacy scripts and help map them to the modern architecture we've designed. 

Please share:

1. **gcm_setup** - The monolithic setup script
2. **gcm_run.j** - The run script template
3. Any additional context files like:
   - Example configuration files it reads
   - Directory structures it creates
   - Component-specific setup snippets
   - Any auxiliary scripts it calls

I'll analyze them to:
- Extract what configuration parameters are currently handled
- Identify component-specific setup logic
- Map to our component handler interface
- Show how the wizard questions would replace command-line/interactive prompts
- Convert the monolithic logic into our modular system
- Create the registry entries for discovered components

Just paste the scripts (or relevant portions if they're very long) and I'll do the extraction and mapping!




**ChatGSFC**
Perfect! Now I can analyze these legacy scripts and map them to our modern architecture. Let me extract the key patterns:

## Analysis of Legacy gcm_setup.txt

### Key Configuration Parameters Collected:


**ChatGSFC**
Now I have a comprehensive view of these legacy scripts! Let me do the analysis and mapping to our modern architecture:

## Legacy System Analysis and Mapping

The legacy GEOS GCM scripts reveal a sophisticated but monolithic system. Here's how to map it to our modern component architecture:

## Key Components Discovered

### 1. **Identified Model Components**

```yaml
# registry.yaml (extracted from legacy system)
version: 1.0

components:
  geos_agcm:
    type: atmosphere
    name: "GEOS Atmosphere (FV3)"
    config_module: "components.atmosphere.geos.config_handler"
    config_class: "GEOSConfigHandler"
    
    wizard:
      questions: "components/atmosphere/geos/wizard_questions.yaml"
      defaults: "components/atmosphere/geos/wizard_defaults.yaml"
    
    provides:
      - atmosphere_state
      - atmosphere_fluxes
    
    requires: []
  
  mom5:
    type: ocean
    name: "MOM5 Ocean Model (Legacy)"
    config_module: "components.ocean.mom5.config_handler"
    config_class: "MOM5ConfigHandler"
    
    wizard:
      questions: "components/ocean/mom5/wizard_questions.yaml"
    
    provides:
      - ocean_state
      - sea_surface_temperature
    
    requires:
      - atmosphere_fluxes
    
    deprecated: true
    deprecation_warning: |
      MOM5 is known to have issues (see GitHub GEOS-ESM/MOM5 issue #19)
      Consider using MOM6 instead.
  
  mom6:
    type: ocean
    name: "MOM6 Ocean Model"
    config_module: "components.ocean.mom6.config_handler"
    config_class: "MOM6ConfigHandler"
    
    wizard:
      questions: "components/ocean/mom6/wizard_questions.yaml"
      defaults: "components/ocean/mom6/wizard_defaults.yaml"
    
    grid_catalog: "components/ocean/mom6/mom6_grid_catalog.yaml"
    
    provides:
      - ocean_state
      - sea_surface_temperature
    
    requires:
      - atmosphere_fluxes
  
  mitgcm:
    type: ocean
    name: "MIT General Circulation Model"
    config_module: "components.ocean.mitgcm.config_handler"
    config_class: "MITgcmConfigHandler"
    
    wizard:
      questions: "components/ocean/mitgcm/wizard_questions.yaml"
    
    provides:
      - ocean_state
    
    requires:
      - atmosphere_fluxes
    
    constraints:
      atmosphere_resolution: ["c90"]  # Only works with c90
  
  data_ocean:
    type: ocean
    name: "Prescribed SST Data Ocean"
    config_module: "components.ocean.data_ocean.config_handler"
    config_class: "DataOceanConfigHandler"
    
    wizard:
      questions: "components/ocean/data_ocean/wizard_questions.yaml"
    
    provides:
      - sea_surface_temperature
    
    requires: []
  
  cice4:
    type: ice
    name: "CICE4 Sea Ice Model (Legacy)"
    config_module: "components.ice.cice4.config_handler"
    config_class: "CICE4ConfigHandler"
    
    deprecated: true
    
    provides:
      - sea_ice_state
    
    requires:
      - atmosphere_fluxes
      - ocean_state
  
  cice6:
    type: ice
    name: "CICE6 Sea Ice Model"
    config_module: "components.ice.cice6.config_handler"
    config_class: "CICE6ConfigHandler"
    
    wizard:
      questions: "components/ice/cice6/wizard_questions.yaml"
    
    provides:
      - sea_ice_state
    
    requires:
      - atmosphere_fluxes
      - ocean_state
    
    constraints:
      ocean_component: ["mom6"]  # CICE6 only works with MOM6

# Validated component combinations
validated_configurations:
  coupled_mom6:
    description: "Fully coupled with MOM6 and CICE6"
    components:
      atmosphere: geos_agcm
      ocean: mom6
      ice: cice6
  
  coupled_mom5:
    description: "Legacy coupled with MOM5 and CICE4"
    components:
      atmosphere: geos_agcm
      ocean: mom5
      ice: cice4
    deprecated: true
  
  mitgcm_coupled:
    description: "Coupled with MIT ocean (c90 only)"
    components:
      atmosphere: geos_agcm
      ocean: mitgcm
    constraints:
      atmosphere_resolution: "c90"
  
  atmosphere_only:
    description: "Atmosphere with prescribed SST"
    components:
      atmosphere: geos_agcm
      ocean: data_ocean
```

### 2. **Wizard Questions (Extracted from Interactive Prompts)**

```yaml
# questions/geos_base_questions.yaml
version: 1.0
question_set: "geos_base_config"

questions:
  - id: experiment_name
    prompt: "Experiment ID"
    type: string
    required: true
    validation:
      pattern: "^[a-zA-Z0-9_-]+$"
    help: "Unique identifier for this experiment"
  
  - id: experiment_description
    prompt: "1-line Experiment Description"
    type: string
    required: true
    help: "Brief description of the experiment purpose"
  
  - id: clone_experiment
    prompt: "Do you wish to CLONE an old experiment?"
    type: confirm
    required: false
    default: false
    followup_if_true: "clone_questions.yaml"
  
  - id: atmosphere_resolution
    prompt: "Atmospheric Horizontal Resolution code"
    type: choice
    required: true
    catalog: "atmosphere_resolution_catalog.yaml"
    catalog_key: "resolutions"
    help: "Higher resolution = more accurate but much slower"
  
  - id: atmosphere_vertical_levels
    prompt: "Atmospheric Model Vertical Resolution (LM)"
    type: integer
    required: false
    default: 181
    help: "Number of vertical levels in atmosphere"
  
  - id: microphysics_scheme
    prompt: "Atmospheric Model Microphysics"
    type: choice
    required: false
    default: "GFDL_1M"
    options:
      - value: "BACM_1M"
        label: "BACM_1M -- 3-phase 1-moment Bacmeister et al"
      - value: "GFDL_1M"
        label: "GFDL_1M -- 6-phase 1-moment GFDL"
      - value: "MGB2_2M"
        label: "MGB2_2M -- 5 or 6-phase 2-moment Morrison & Gettleman"
  
  - id: use_ioserver
    prompt: "Do you wish to use IOSERVER?"
    type: confirm
    required: false
    default_condition:
      - if: "atmosphere_resolution in ['c180', 'c360', 'c720', 'c1120', 'c1440', 'c2880', 'c5760']"
        then: true
      - else: false
    help: "IOSERVER improves I/O performance for high-resolution runs"
  
  - id: coupled_ocean
    prompt: "Do you wish to run the COUPLED Ocean/Sea-Ice Model?"
    type: confirm
    required: false
    default: false
    followup_if_true: "ocean_coupled_questions.yaml"
    followup_if_false: "ocean_data_questions.yaml"
  
  - id: simulation_length
    prompt: "Simulation length (days)"
    type: integer
    required: true
    default: 10
    validation:
      min: 1
      max: 36500  # 100 years
  
  - id: output_frequency
    prompt: "Primary output frequency"
    type: choice
    required: false
    default: "daily"
    options:
      - value: "hourly"
        label: "Hourly"
      - value: "6hourly"
        label: "6-hourly"
      - value: "daily"
        label: "Daily"
      - value: "monthly"
        label: "Monthly"
```

```yaml
# questions/ocean_coupled_questions.yaml
version: 1.0
question_set: "coupled_ocean"

questions:
  - id: ocean_model
    prompt: "Choose an Ocean Model"
    type: choice
    required: true
    default: "MOM6"
    options:
      - value: "MOM5"
        label: "MOM5 (Legacy - has known issues)"
        deprecation_warning: "MOM5 has known problems (GitHub issue #19)"
      - value: "MOM6"
        label: "MOM6 (Recommended)"
        followup: "components/ocean/mom6/wizard_questions.yaml"
      - value: "MIT"
        label: "MIT"
        followup: "components/ocean/mitgcm/wizard_questions.yaml"
        parameters:
          constraints:
            atmosphere_resolution: "c90"
  
  - id: sea_ice_model
    prompt: "Choose a Sea Ice Model"
    type: choice
    required: true
    default: "CICE6"
    options:
      - value: "CICE4"
        label: "CICE4 (Legacy)"
        deprecated: true
      - value: "CICE6"
        label: "CICE6 (Recommended)"
        followup: "components/ice/cice6/wizard_questions.yaml"
        constraints:
          ocean_model: ["MOM6"]  # CICE6 requires MOM6
```

### 3. **Component Handler Example - MOM6**

```python
# components/ocean/mom6/config_handler.py
"""MOM6 configuration handler extracted from legacy gcm_setup logic"""

from pathlib import Path
from typing import Dict, Any, List
import yaml

from component_interface import ComponentConfigHandler

class MOM6ConfigHandler(ComponentConfigHandler):
    """Configuration handler for MOM6 ocean model"""
    
    def __init__(self, component_id: str, config: Dict[str, Any], model_root: Path):
        super().__init__(component_id, config, model_root)
        
        # MOM6 has hardcoded resolutions based on atmosphere
        self.supported_configs = {
            'c12': {
                'NX': 3, 'NY': 2, 'IM': 72, 'JM': 36, 'LM': 50,
                'layout': [3, 2], 'grid_type': 'tripolar'
            },
            'c90': {
                'NX': 90, 'NY': 2, 'IM': 540, 'JM': 458, 'LM': 50,
                'layout': [90, 2], 'grid_type': 'tripolar'
            },
            'c180': {
                'NX': 36, 'NY': 30, 'IM': 1440, 'JM': 1080, 'LM': 75,
                'layout': [36, 30], 'grid_type': 'tripolar'
            }
        }
    
    def _get_component_path(self) -> str:
        return "ocean/mom6"
    
    def validate_configuration(self) -> List[str]:
        """Validate MOM6 configuration"""
        errors = []
        
        # Get atmosphere resolution to determine ocean grid
        atm_res = self.get_global_config('geos_agcm.resolution')
        if not atm_res:
            errors.append("MOM6 requires atmosphere resolution to be specified")
            return errors
        
        if atm_res not in self.supported_configs:
            supported = list(self.supported_configs.keys())
            errors.append(
                f"MOM6 only supports atmosphere resolutions: {supported}. "
                f"Got: {atm_res}"
            )
        
        return errors
    
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """Generate MOM6 configuration files"""
        generated = []
        
        # Get atmosphere resolution to determine ocean configuration
        atm_res = self.get_global_config('geos_agcm.resolution')
        mom6_params = self.supported_configs[atm_res]
        
        # Extract from hierarchical config
        mom6_config = {
            **mom6_params,
            # Override with any user-specified values
            'DT_OCEAN': self.get_config('timestep.ocean', mom6_params.get('DT_OCEAN', 3600)),
        }
        
        # Write MOM6 component config (hierarchical YAML)
        component_yaml = self.write_component_config(config_dir)
        generated.append(component_yaml)
        
        # Write MOM_input (legacy format)
        mom_input = self._write_mom_input(config_dir, mom6_config)
        generated.append(mom_input)
        
        # Write MOM_override
        mom_override = self._write_mom_override(config_dir, mom6_config)
        generated.append(mom_override)
        
        # Copy other MOM6 files from template directory
        template_dir = self.component_dir / "templates" / f"{mom6_params['IM']}x{mom6_params['JM']}"
        for template_file in ['diag_table', 'data_table', 'input.nml']:
            if (template_dir / template_file).exists():
                target = config_dir / template_file
                shutil.copy2(template_dir / template_file, target)
                generated.append(target)
        
        return generated
    
    def _prepare_component_config(self) -> Dict[str, Any]:
        """Prepare MOM6 config with derived parameters"""
        atm_res = self.get_global_config('geos_agcm.resolution')
        mom6_params = self.supported_configs[atm_res]
        
        config = {
            'grid': {
                'atmosphere_resolution': atm_res,
                'nx': mom6_params['NX'],
                'ny': mom6_params['NY'],
                'im': mom6_params['IM'],
                'jm': mom6_params['JM'],
                'lm': mom6_params['LM'],
                'layout': mom6_params['layout'],
                'grid_type': mom6_params['grid_type'],
            },
            'timestep': {
                'ocean': self.get_config('timestep.ocean', 3600),
                'thermodynamics': self.get_config('timestep.thermodynamics', 3600),
            },
            'simulation': {
                'start_year': self.get_global_config('simulation.start_year'),
                'end_year': self.get_global_config('simulation.end_year'),
            },
            # Add any additional MOM6-specific parameters
            **self.config
        }
        
        return config
    
    def get_resource_requirements(self) -> Dict[str, Any]:
        """Calculate MOM6 resource requirements"""
        atm_res = self.get_global_config('geos_agcm.resolution')
        mom6_params = self.supported_configs[atm_res]
        
        cores = mom6_params['NX'] * mom6_params['NY']
        
        # Memory estimate (simplified)
        im, jm, lm = mom6_params['IM'], mom6_params['JM'], mom6_params['LM']
        memory_per_core_mb = (im * jm * lm * 8) / (cores * 1024 * 1024) * 1.5
        
        return {
            'cores': cores,
            'memory_per_core_mb': memory_per_core_mb,
            'total_memory_gb': (cores * memory_per_core_mb) / 1024,
            'layout': mom6_params['layout'],
        }
    
    def _write_mom_input(self, config_dir: Path, config: Dict) -> Path:
        """Write MOM_input file (legacy format)"""
        output_file = config_dir / "MOM_input"
        
        with open(output_file, 'w') as f:
            f.write("! MOM6 Input Configuration\n")
            f.write(f"! Generated for {config['IM']}x{config['JM']} grid\n\n")
            
            # Grid configuration
            f.write("! Grid\n")
            f.write(f"NX = {config['NX']}\n")
            f.write(f"NY = {config['NY']}\n")
            f.write(f"LAYOUT = {config['layout'][0]}, {config['layout'][1]}\n")
            f.write(f"NIGLOBAL = {config['IM']}\n")
            f.write(f"NJGLOBAL = {config['JM']}\n")
            f.write(f"NK = {config['LM']}\n\n")
            
            # Timestep
            f.write("! Timestep\n")
            f.write(f"DT = {config['DT_OCEAN']}\n")
            f.write(f"DT_THERM = {config.get('DT_THERM', config['DT_OCEAN'])}\n\n")
            
            # Other parameters from legacy system
            f.write("! Physics\n")
            f.write("USE_REGRIDDING = True\n")
            f.write("THICKNESSDIFFUSE = True\n")
            f.write("THICKNESSDIFFUSE_FIRST = True\n")
        
        return output_file
    
    def _write_mom_override(self, config_dir: Path, config: Dict) -> Path:
        """Write MOM_override file"""
        output_file = config_dir / "MOM_override"
        
        # Get coupling timestep from global config
        heartbeat_dt = self.get_global_config('coupling.heartbeat_dt', config['DT_OCEAN'])
        
        with open(output_file, 'w') as f:
            f.write("! MOM6 Override Parameters\n")
            f.write(f"! Coupling timestep: {heartbeat_dt}s\n\n")
            
            # Override timestep to match coupling
            f.write(f"DT = {heartbeat_dt}\n")
            f.write(f"DT_THERM = {heartbeat_dt}\n")
        
        return output_file
```

### 4. **Resource Calculation (From gcm_run.j Analysis)**

The legacy system has sophisticated resource management:

```python
# resource_calculator.py (extracted patterns)
"""Resource calculation logic extracted from gcm_run.j"""

class LegacyResourceCalculator:
    """Replicate resource calculation logic from legacy system"""
    
    def __init__(self, config: Dict[str, Any]):
        self.config = config
        
    def calculate_total_resources(self) -> Dict[str, Any]:
        """Calculate resources following legacy gcm_run.j logic"""
        
        # Get component layouts
        atm_nx = self.config.get('geos_agcm', {}).get('layout', {}).get('nx', 1)
        atm_ny = self.config.get('geos_agcm', {}).get('layout', {}).get('ny', 1)
        model_npes = atm_nx * atm_ny
        
        # Ocean cores (if coupled)
        ocean_cores = 0
        if self.config.get('components', {}).get('ocean') in ['mom6', 'mom5', 'mitgcm']:
            ocean_layout = self.config.get('mom6', {}).get('grid', {}).get('layout', [1, 1])
            ocean_cores = ocean_layout[0] * ocean_layout[1]
        
        # IO Server calculation (from legacy logic)
        use_ioserver = self.config.get('system', {}).get('use_ioserver', False)
        cores_per_node = self.config.get('system', {}).get('cores_per_node', 48)
        
        if use_ioserver:
            # Legacy calculation: frontend PEs = 10% of model PEs
            frontend_pes = max(1, int(model_npes * 0.1))
            
            # Backend PEs calculation
            backend_pes = max(frontend_pes, cores_per_node)
            
            # Number of IO server nodes
            num_model_nodes = (model_npes + cores_per_node - 1) // cores_per_node
            num_oserver_nodes = max(1, num_model_nodes // 6)  # Legacy heuristic
            
            total_cores = model_npes + (num_oserver_nodes * cores_per_node)
            ioserver_info = {
                'enabled': True,
                'frontend_pes': frontend_pes,
                'backend_pes': backend_pes,
                'oserver_nodes': num_oserver_nodes,
            }
        else:
            total_cores = model_npes
            ioserver_info = {'enabled': False}
        
        # Total nodes calculation
        total_nodes = (total_cores + cores_per_node - 1) // cores_per_node
        
        return {
            'model_npes': model_npes,
            'ocean_cores': ocean_cores,
            'total_cores': total_cores,
            'total_nodes': total_nodes,
            'cores_per_node': cores_per_node,
            'ioserver': ioserver_info,
        }
```

### 5. **Template System (From Sed Substitution Analysis)**

The legacy system uses extensive `sed` templating. Here's the modern equivalent:

```python
# template_processor.py
"""Modern replacement for legacy sed-based templating"""

class LegacyTemplateProcessor:
    """Process templates using patterns from legacy gcm_setup sedfile"""
    
    def __init__(self, config: Dict[str, Any], system_info: Dict[str, Any]):
        self.config = config
        self.system_info = system_info
        
        # Build substitution dictionary from legacy sed patterns
        self.substitutions = self._build_substitution_dict()
    
    def _build_substitution_dict(self) -> Dict[str, str]:
        """Build substitution dictionary based on legacy sed patterns"""
        
        # Extract component flags (like {{ COUPLED }}, {{ MOM6 }}, etc.)
        component_flags = {}
        
        # Set component flags based on active components
        active_components = self.config.get('components', {})
        
        # Ocean component flags
        if active_components.get('ocean') == 'mom6':
            component_flags['MOM6'] = ''
            component_flags['MOM5'] = '#DELETE'
            component_flags['MIT'] = '#DELETE'
            component_flags['DATAOCEAN'] = '#DELETE'
            component_flags['COUPLED'] = ''
        elif active_components.get('ocean') == 'mom5':
            component_flags['MOM5'] = ''
            component_flags['MOM6'] = '#DELETE'
            component_flags['MIT'] = '#DELETE'
            component_flags['DATAOCEAN'] = '#DELETE'
            component_flags['COUPLED'] = ''
        elif active_components.get('ocean') == 'data_ocean':
            component_flags['DATAOCEAN'] = ''
            component_flags['MOM6'] = '#DELETE'
            component_flags['MOM5'] = '#DELETE'
            component_flags['MIT'] = '#DELETE'
            component_flags['COUPLED'] = '#DELETE'
        
        # Ice component flags
        if active_components.get('ice') == 'cice6':
            component_flags['CICE6'] = ''
            component_flags['CICE4'] = '#DELETE'
        elif active_components.get('ice') == 'cice4':
            component_flags['CICE4'] = ''
            component_flags['CICE6'] = '#DELETE'
        
        # Build full substitution dictionary
        substitutions = {
            # Experiment parameters
            'EXPID': self.config.get('experiment', {}).get('name', 'test'),
            'EXPDSC': self.config.get('experiment', {}).get('description', 'Test experiment'),
            'EXPDIR': str(self.system_info.get('experiment_directory', '/tmp/test')),
            'HOMDIR': str(self.system_info.get('home_directory', '/tmp/test')),
            
            # Grid parameters
            'AGCM_IM': self.config.get('geos_agcm', {}).get('resolution', 'c90'),
            'AGCM_LM': str(self.config.get('geos_agcm', {}).get('vertical_levels', 181)),
            'NX': str(self.config.get('geos_agcm', {}).get('layout', {}).get('nx', 1)),
            'NY': str(self.config.get('geos_agcm', {}).get('layout', {}).get('ny', 1)),
            
            # Ocean parameters (if present)
            'OGCM_IM': str(self.config.get('mom6', {}).get('grid', {}).get('im', 540)),
            'OGCM_JM': str(self.config.get('mom6', {}).get('grid', {}).get('jm', 458)),
            'OGCM_LM': str(self.config.get('mom6', {}).get('grid', {}).get('lm', 50)),
            'OGCM_NX': str(self.config.get('mom6', {}).get('grid', {}).get('nx', 90)),
            'OGCM_NY': str(self.config.get('mom6', {}).get('grid', {}).get('ny', 2)),
            
            # Timestep parameters
            'DT': str(self.config.get('coupling', {}).get('heartbeat_dt', 3600)),
            'OCEAN_DT': str(self.config.get('mom6', {}).get('timestep', {}).get('ocean', 3600)),
            
            # System parameters
            'USE_IOSERVER': '1' if self.config.get('system', {}).get('use_ioserver') else '0',
            'NCPUS_PER_NODE': str(self.config.get('system', {}).get('cores_per_node', 48)),
            
            # Batch system parameters
            'RUN_T': self.system_info.get('walltime', '12:00:00'),
            'RUN_P': self._format_batch_pe_config(),
            
            # Component flags
            **component_flags,
            
            # Microphysics flags
            'GFDL_1M_': '' if self.config.get('geos_agcm', {}).get('microphysics') == 'GFDL_1M' else '#',
            'BACM_1M_': '' if self.config.get('geos_agcm', {}).get('microphysics') == 'BACM_1M' else '#',
            'MGB2_2M_': '' if self.config.get('geos_agcm', {}).get('microphysics') == 'MGB2_2M' else '#',
            
            # Site-specific parameters
            'SITE': self.system_info.get('site', 'NCCS'),
            'GEOSDIR': str(self.system_info.get('model_root', '/discover/swdev/gmao_SIteam/GEOSgcm')),
        }
        
        return substitutions
    
    def _format_batch_pe_config(self) -> str:
        """Format batch PE configuration based on site"""
        site = self.system_info.get('site', 'NCCS')
        nodes = self.system_info.get('nodes_required', 1)
        cores_per_node = self.config.get('system', {}).get('cores_per_node', 48)
        
        if site == 'NCCS':
            return f"SBATCH --nodes={nodes} --ntasks-per-node={cores_per_node}"
        elif site == 'NAS':
            return f"PBS -l select={nodes}:ncpus={cores_per_node}:mpiprocs={cores_per_node}"
        else:
            return f"# {nodes} nodes, {cores_per_node} cores per node"
    
    def process_template(self, template_content: str) -> str:
        """Process template content with substitutions"""
        result = template_content
        
        for key, value in self.substitutions.items():
            # Handle both {{ KEY }} and simple KEY patterns
            result = result.replace(f"{{{{{key}}}}}", str(value))
            result = result.replace(f"{{{{ {key} }}}}", str(value))
        
        # Handle #DELETE patterns (remove entire lines)
        lines = result.split('\n')
        filtered_lines = []
        
        for line in lines:
            if '#DELETE' in line:
                continue  # Skip this line entirely
            else:
                filtered_lines.append(line)
        
        return '\n'.join(filtered_lines)
```

## Modern Workflow Implementation

Now let me show how this maps to our modern system:

```python
#!/usr/bin/env python3
# wizard.py (GEOS-specific implementation)

from pathlib import Path
from typing import Dict, Any
import questionary
import yaml

class GEOSWizard:
    """GEOS GCM configuration wizard"""
    
    def __init__(self):
        self.answers = {}
        self.component_registry = self._load_registry()
    
    def run_full_questionnaire(self) -> Dict[str, Any]:
        """Run complete GEOS questionnaire"""
        
        print("=" * 60)
        print("GEOS GCM Configuration Wizard")
        print("=" * 60)
        
        # Basic experiment info (from legacy prompts)
        self._ask_basic_experiment_info()
        
        # Clone workflow (if requested)
        if self.answers.get('clone_experiment'):
            return self._handle_clone_workflow()
        
        # Atmosphere configuration
        self._ask_atmosphere_config()
        
        # Ocean configuration
        self._ask_ocean_config()
        
        # Ice configuration (if coupled ocean)
        if self.answers.get('coupled_ocean'):
            self._ask_ice_config()
        
        # System configuration
        self._ask_system_config()
        
        # Convert to hierarchical structure
        return self._build_hierarchical_config()
    
    def _ask_basic_experiment_info(self):
        """Ask basic experiment information"""
        
        self.answers['experiment_name'] = questionary.text(
            "Experiment ID:",
            validate=lambda x: len(x) > 0 and x.replace('_', '').replace('-', '').isalnum()
        ).ask()
        
        self.answers['experiment_description'] = questionary.text(
            "1-line Experiment Description:",
            validate=lambda x: len(x) > 0
        ).ask()
        
        self.answers['clone_experiment'] = questionary.confirm(
            "Do you wish to CLONE an old experiment?",
            default=False
        ).ask()
    
    def _ask_atmosphere_config(self):
        """Ask atmosphere configuration questions"""
        
        # Resolution (from legacy HRCODE prompt)
        resolution_choices = [
            questionary.Choice("c12 -- 8 deg (750.0 km)", "c12"),
            questionary.Choice("c24 -- 4 deg (375.0 km)", "c24"),
            questionary.Choice("c48 


**User**
Are you done?


**ChatGSFC**
No, I apologize - I'm generating a lot of content. Let me create a more concise summary document instead of generating the full implementation. Here's the complete analysis:

## Complete Legacy System Mapping

Let me provide you with a focused extraction and mapping document:

---

# GEOS GCM Legacy System → Modern Architecture Mapping

## Components Identified

From the legacy scripts, I've identified these components:

| Legacy Name | Modern Component ID | Config Files | Notes |
|-------------|-------------------|--------------|-------|
| GEOS FV3 Atmosphere | `geos_agcm` | AGCM.rc, CAP.rc, HISTORY.rc | Cubed-sphere atmosphere |
| MOM6 Ocean | `mom6` | MOM_input, MOM_override, diag_table, data_table, input.nml | Preferred ocean model |
| MOM5 Ocean | `mom5` | input.nml, field_table | Deprecated, has known issues |
| MIT Ocean | `mitgcm` | data (namelist) | Only works with c90 atmosphere |
| Data Ocean | `data_ocean` | SST/ICE data files | Prescribed SST |
| CICE6 Sea Ice | `cice6` | ice_in | Requires MOM6 |
| CICE4 Sea Ice | `cice4` | (legacy format) | Deprecated |

## Key Configuration Parameters Extracted

### From Interactive Prompts in gcm_setup:

```yaml
# Mapping of legacy prompts → modern hierarchical config

experiment:
  name: EXPID                    # "Enter Experiment ID"
  description: EXPDSC            # "Enter 1-line Description"
  clone_from: null               # "CLONE old experiment?"

geos_agcm:
  resolution: HRCODE             # "Enter Atmospheric Horizontal Resolution"
                                 # Options: c12, c24, c48, c90, c180, c360, c720, c1120, c1440, c2880, c5760
                                 # Plus stretched: c270, c540, c1080, c1536, c2160
  
  vertical_levels: AGCM_LM       # "Enter Vertical Resolution LM" (default: 181)
  
  microphysics: CLDMICRO         # "Enter Microphysics"
                                 # Options: BACM_1M, GFDL_1M, MGB2_2M (default: GFDL_1M)
  
  layout:
    nx: NX                       # Computed from resolution
    ny: NY                       # Computed from resolution

coupling:
  coupled_ocean: OGCM            # "Run COUPLED Ocean/Sea-Ice?" (TRUE/FALSE)
  heartbeat_dt: HEARTBEAT        # "Enter HEARTBEAT_DT" (timestep in seconds)

# If coupled_ocean == TRUE:
components:
  ocean: OCNMODEL                # "Choose Ocean Model"
                                 # Options: MOM5, MOM6 (default), MIT
  ice: SEAICEMODEL               # "Choose Seaice Model"
                                 # Options: CICE4, CICE6 (default)

# MOM6-specific (derived from atmosphere resolution):
mom6:
  grid:
    # Hardcoded mappings in legacy system:
    # c12  → NX=3, NY=2, IM=72, JM=36, LM=50
    # c90  → NX=90, NY=2, IM=540, JM=458, LM=50
    # c180 → NX=36, NY=30, IM=1440, JM=1080, LM=75
    nx: OGCM_NX
    ny: OGCM_NY
    im: OGCM_IM
    jm: OGCM_JM
    lm: OGCM_LM
  timestep:
    ocean: OCEAN_DT              # Must match HEARTBEAT_DT

# If coupled_ocean == FALSE (Data Ocean):
data_ocean:
  resolution: HRCODE             # "Enter Data Ocean Resolution"
                                 # Options: o1 (360x180), o2 (1440x720), o3 (2880x1440), cs (cubed-sphere)
  dataset:                       # Derived from choice:
    sst_file: SSTFILE            # o1=Reynolds, o2=MERRA2, o3=OSTIA
    ice_file: ICEFILE

system:
  use_ioserver: DO_IOS           # "Use IOSERVER?" (auto-true for high-res)
  processor_type: MODEL          # "Processor Type" (mil, cas) [NCCS-specific]
  cores_per_node: NCPUS_PER_NODE # Site-dependent
  site: SITE                     # NCCS or NAS

simulation:
  job_segment: JOB_SGMT          # Segment length
  num_segments: NUM_SGMT         # Number of segments
  start_date: BEG_DATE           # Start date (YYYYMMDD HHMMSS)
  end_date: END_DATE             # End date (YYYYMMDD HHMMSS)

paths:
  experiment_root: EXPDIR        # Where experiment lives
  home_directory: HOMDIR         # Where scripts live
  boundary_conditions: BCSDIR    # BC base path
  model_installation: GEOSDIR    # Model installation
```

## Directory Structure Created

```
Legacy:                              Modern:
-------                              -------
$HOMDIR/ (scripts)        →         experiment/scripts/ (wrappers)
  gcm_run.j                          run_model.sh
  AGCM.rc                   →        config/AGCM.rc
  CAP.rc                    →        config/CAP.rc
  HISTORY.rc                →        config/HISTORY.rc
  MOM_input                 →        config/MOM_input
  MOM_override              →        config/MOM_override
  ice_in                    →        config/ice_in

$EXPDIR/ (experiment)      →        experiment/
  restarts/                          restarts/
  holding/                           output/holding/
  archive/                           archive/
  post/                              post/
  plot/                              plot/
  scratch/                           scratch/ (or TSE_TMPDIR link)
  RESTART/ (ocean)          →        restart/ocean/
```

## Key Derived Parameters

From the legacy system, these are **computed** not asked:

```python
# Derived in legacy system → should be in component rules

# 1. Atmosphere grid dimensions (from resolution)
if resolution == 'c90':
    AGCM_IM = 'c90'
    AGCM_JM = 540  # Computed
    AGCM_NF = 6    # Cubed-sphere faces

# 2. MOM6 ocean grid (from atmosphere resolution)
if atmosphere == 'c180' and ocean == 'mom6':
    OGCM_NX = 36
    OGCM_NY = 30
    OGCM_IM = 1440
    OGCM_JM = 1080
    OGCM_LM = 75
    OGCM_NPROCS = OGCM_NX * OGCM_NY  # = 1080 cores

# 3. IO Server nodes (if enabled)
if use_ioserver:
    NUM_MODEL_NODES = ceil(MODEL_NPES / NCPUS_PER_NODE)
    NUM_FRONTEND_PES = MODEL_NPES * 0.1
    NUM_BACKEND_PES = max(NUM_FRONTEND_PES, NCPUS_PER_NODE)
    NUM_OSERVER_NODES = max(1, NUM_MODEL_NODES / 6)

# 4. Boundary condition paths
BCSRES = f"{ATMOS_RES}_{OCEAN_RES}"
TILEDATA = f"{ATMOS_RES}_{OCEAN_RES}_Pfafstetter.til"

# 5. Ocean/Atmosphere coupling constraint
OCEAN_DT = HEARTBEAT_DT  # Must be equal!
```

## Runtime Configuration Synchronization

The legacy `gcm_run.j` does **runtime configuration edits** - this is important:

```python
# From gcm_run.j - runtime edits to ensure consistency

# At runtime, sync coupling timestep across all components:
HEARTBEAT_DT = read_from('CAP.rc', 'HEARTBEAT_DT')

# Update AGCM.rc
sed('AGCM.rc', f'OGCM_RUN_DT: {HEARTBEAT_DT}')

# Update MOM_override
sed('MOM_override', f'DT = {HEARTBEAT_DT}')
sed('MOM_override', f'DT_THERM = {HEARTBEAT_DT}')

# Update ice_in
sed('ice_in', f'dt = {HEARTBEAT_DT}')
```

**This suggests**: The master config should be re-extracted at runtime if user edits CAP.rc!

## Complete Modern Implementation

Let me now provide the complete modern implementation files. This will be substantial - shall I create them as separate code blocks that you can save individually?

Would you like me to provide:

1. **Complete registry.yaml** with all GEOS components
2. **All wizard question files** (base + component-specific)
3. **Component handler implementations** (GEOS, MOM6, CICE6, data_ocean)
4. **Grid catalog** with the hardcoded resolution mappings
5. **Updated make_experiment.py** that handles the template substitution
6. **Runtime configuration sync script** (replaces the sed logic in gcm_run.j)

Or would you prefer I focus on a specific part first?


**User**
Were you able to identify a set of distinct steps in experiment setup that would make sense to extract as separate python procedures/scripts?   I.e., does make_experiment.py do everything or does it delegate to other procedures?


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_qIH6YDS5T5Wawj8hgWTSIQ","name":"file_search","args":"{\"query\":\"linkbcs boundary conditions link setup tiles grid\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.4738\nContent: echo \"Enter the choice of ${C1}Land Surface Boundary Conditions${CN} using: ${C2}ICA${CN} (Icarus), ${C2}NL3${CN} (Icarus-NLv3), ${C2}v14${CN} (v14_BETA) or ${C2}v12${CN} (Default)\"\nset   LSM_BCS  = $<\nif( .$LSM_BCS == . ) set LSM_BCS = \"v12\"\nif( `echo $LSM_BCS | tr '[:upper:]' '[:lower:]'` == \"ica\" ) then\n    set LSM_BCS      = \"ICA\"\n    set LSM_PARMS    = \"#DELETE\"\n    set EMIP_BCS_IN  = \"GM4\"\n    set EMIP_OLDLAND = \"\"\n    set EMIP_NEWLAND = \"#DELETE\"\n    set EMIP_MERRA2  = \"MERRA2\"\n    set GWD_IN_BCS   = \"FALSE\"\nelse if( `echo $LSM_BCS | tr '[:upper:]' '[:lower:]'` == \"nl3\" ) then\n    set LSM_BCS      = \"NL3\"\n    set LSM_PARMS    = \"\"\n    set EMIP_BCS_IN  = \"NL3\"\n    set EMIP_OLDLAND = \"#DELETE\"\n    set EMIP_NEWLAND = \"\"\n    set EMIP_MERRA2  = \"MERRA2_NewLand\"\n    set GWD_IN_BCS   = \"FALSE\"\nelse if( `echo $LSM_BCS | tr '[:upper:]' '[:lower:]'` == \"v12\" ) then\n    set LSM_BCS      = \"v12\"\n    set LSM_PARMS    = \"\"\n    set EMIP_BCS_IN  = \"NL3\"\n    set EMIP_OLDLAND = \"#DELETE\"\n    set EMIP_NEWLAND = \"\"\n    set EMIP_MERRA2  = \"MERRA2_NewLand\"\n    set GWD_IN_BCS   = \"TRUE\"\nelse if( `echo $LSM_BCS | tr '[:upper:]' '[:lower:]'` == \"v14\" ) then\n    set LSM_BCS      = \"v14\"\n    set LSM_PARMS    = \"\"\n    set EMIP_BCS_IN  = \"NL3\"\n    set EMIP_OLDLAND = \"#DELETE\"\n    set EMIP_NEWLAND = \"\"\n    set EMIP_MERRA2  = \"MERRA2_NewLand\"\n    set GWD_IN_BCS   = \"TRUE\"\nelse\n    echo\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file1 (gcm_run.txt)\nRelevance: 0.4461\nContent: if ( $firstword == \"::\" ) goto done\n\n   if ( $firstchar != \"#\" ) then\n      set collection  = `echo $firstword | sed -e \"s/'//g\"`\n      set collections = `echo $collections $collection`\n      if ( $secondword == :: ) goto done\n   endif\n\n   if ( $firstword == COLLECTIONS: ) then\n      set collections = `echo $secondword | sed -e \"s/'//g\"`\n   endif\nend\n\ndone:\n   foreach collection ( $collections )\n      if (! -e $EXPDIR/$collection )         mkdir $EXPDIR/$collection\n      if (! -e $EXPDIR/holding/$collection ) mkdir $EXPDIR/holding/$collection\n   end\n\n#######################################################################\n#                        Link Boundary Datasets\n#######################################################################\nsetenv BCSDIR    {{ BCSDIR }}\n{{ DATAOCEAN }}setenv SSTDIR    {{ SSTDIR }}\nsetenv BCRSLV    {{ ATMOStag }}_{{ OCEANtag }}\n{{ MOM5 }}setenv SSTDIR  {{ COUPLEDIR }}/SST/MERRA2/${OGCM_IM}x${OGCM_JM}/v1\n{{ MOM6 }}setenv SSTDIR  {{ COUPLEDIR }}/SST/MERRA2/${OGCM_IM}x${OGCM_JM}/v1\n\n#this is hard-wired for NAS for now - should make it more general\n{{ DATAOCEAN }}setenv BCTAG `basename $BCSDIR`\n{{ COUPLED }}setenv BCTAG `basename {{ COUPLEDIR }}/{{ OCNMODEL }}/${OGCM_IM}x${OGCM_JM}`\nsetenv EMISSIONS {{ EMISSIONS }}\nchmod +x linkbcs\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.4119\nContent: setenv BOUNDARY_DIR /nobackup/gmao_SIteam/ModelData\n              setenv BC_BASE ${BOUNDARY_DIR}/bcs_shared/fvInput/ExtData/esm/tiles\n              setenv BCSDIR  ${BC_BASE}/${LSM_BCS}                                                                         # location of Boundary Conditions\n              setenv REPLAY_ANA_EXPID    ONLY_MERRA2_SUPPORTED                                                             # Default Analysis Experiment for REPLAY\n              setenv REPLAY_ANA_LOCATION ONLY_MERRA2_SUPPORTED                                                             # Default Analysis Location   for REPLAY\n              setenv M2_REPLAY_ANA_LOCATION ${BOUNDARY_DIR}/merra2/data                                                    # Default Analysis Location   for M2 REPLAY\n\n              setenv BCS_INPUT_BASE ${BOUNDARY_DIR}/bcs_shared/make_bcs_inputs/atmosphere     # Base of the new topography layout\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.4114\nContent: setenv BOUNDARY_DIR /ford1/share/gmao_SIteam/ModelData\n              setenv BC_BASE ${BOUNDARY_DIR}/bcs_shared/fvInput/ExtData/esm/tiles\n              setenv BCSDIR  ${BC_BASE}/${LSM_BCS}                                     # location of Boundary Conditions\n              setenv REPLAY_ANA_EXPID    REPLAY_UNSUPPORTED                            # Default Analysis Experiment for REPLAY\n              setenv REPLAY_ANA_LOCATION REPLAY_UNSUPPORTED                            # Default Analysis Location   for REPLAY\n              setenv M2_REPLAY_ANA_LOCATION REPLAY_UNSUPPORTED                         # Default Analysis Location   for M2 REPLAY\n\n              setenv BCS_INPUT_BASE ${BOUNDARY_DIR}/bcs_shared/make_bcs_inputs/atmosphere     # Base of the new topography layout\n\n              setenv SSTDIR     ${BOUNDARY_DIR}/${SSTNAME}/${OGCM_IM}x${OGCM_JM}         # location of SST Boundary Conditions\n              setenv CHMDIR     ${BOUNDARY_DIR}/fvInput_nc3                            # locations of Aerosol Chemistry BCs\n              setenv WRKDIR     $HOME                                                  # user work directory\n              setenv COUPLEDIR  ${BOUNDARY_DIR}/bcs_shared/make_bcs_inputs/ocean       # Coupled Ocean/Atmos Forcing\n              setenv GWDRSDIR   ${BOUNDARY_DIR}/GWD_RIDGE                              # Location of GWD_RIDGE files\nendif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.4105\nContent: setenv BOUNDARY_DIR /ford1/share/gmao_SIteam/ModelData\n              setenv BC_BASE ${BOUNDARY_DIR}/bcs_shared/fvInput/ExtData/esm/tiles\n              setenv BCSDIR  ${BC_BASE}/${LSM_BCS}                                      # location of Boundary Conditions\n              setenv REPLAY_ANA_EXPID    REPLAY_UNSUPPORTED                             # Default Analysis Experiment for REPLAY\n              setenv REPLAY_ANA_LOCATION REPLAY_UNSUPPORTED                             # Default Analysis Location   for REPLAY\n              setenv M2_REPLAY_ANA_LOCATION REPLAY_UNSUPPORTED                          # Default Analysis Location   for M2 REPLAY\n\n              setenv BCS_INPUT_BASE ${BOUNDARY_DIR}/bcs_shared/make_bcs_inputs/atmosphere     # Base of the new topography layout\n\n              setenv SSTDIR     ${BOUNDARY_DIR}/${SSTNAME}/${OGCM_IM}x${OGCM_JM}          # location of SST Boundary Conditions\n              setenv CHMDIR     ${BOUNDARY_DIR}/fvInput_nc3                             # locations of Aerosol Chemistry BCs\n              setenv WRKDIR     $HOME                                                   # user work directory\n              setenv COUPLEDIR  ${BOUNDARY_DIR}/bcs_shared/make_bcs_inputs/ocean        # Coupled Ocean/Atmos Forcing\n              setenv GWDRSDIR   ${BOUNDARY_DIR}/GWD_RIDGE                               # Location of GWD_RIDGE files\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file5 (gcm_setup.txt)\nRelevance: 0.3997\nContent: set EMIP_MERRA2  = \"MERRA2_NewLand\"\n    set GWD_IN_BCS   = \"TRUE\"\nelse\n    echo\n    echo \"${C1} Land Surface Boundary Conditions${CN} must be set equal to ${C2}ICA (Icarus)${CN}, ${C2}NL3 (Icarus-NLv3)${CN}, ${C2}v14${CN} (v14_BETA) or ${C2}v12${CN}!\"\n    goto LSM_BCS\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.3745\nContent: $GEOSBIN/construct_extdata_yaml_list.py GEOS_ChemGridComp.rc\n  touch ExtData.rc\n\nendif\n\n# Move GOCART to use RRTMGP Bands\n# -------------------------------\n# UNCOMMENT THE LINES BELOW IF RUNNING RRTMGP\n#\nset instance_files = `/bin/ls -1 *_instance*.rc`\nforeach instance ($instance_files)\n   /bin/mv $instance $instance.tmp\n   cat $instance.tmp | sed -e '/\\bRRTMG\\b/ s#RRTMG#RRTMGP#' > $instance\n   /bin/rm $instance.tmp\nend\n\n# Link Boundary Conditions for Appropriate Date\n# ---------------------------------------------\nsetenv YEAR $yearc\n./linkbcs\n\n# Get proper ridge scheme GWD internal restart\n# --------------------------------------------\nif ( $rst_by_face == YES ) then\n  echo \"WARNING: The generated gwd_internal_face_x_rst are used\"\n  #foreach n (1 2 3 4 5 6)\n    #/bin/rm gwd_internal_face_${n}_rst\n    #/bin/cp {{ GWDRSDIR }}/gwd_internal_c${AGCM_IM}_face_${n} gwd_internal_face_${n}_rst\n  #end\nelse\n  if (! -e gwd_internal_rst) then\n    echo \"WARNING: gwd_internal_rst not found. Setting NCAR_NRDG to 0\"\n    # Now, if the user has already set an NCAR_NRDG value, we need to\n    # change it to 0. If they haven't set it, we need to add it to the\n    # AGCM.rc file.\n    if ( `grep -c \"NCAR_NRDG:\" AGCM.rc` == 0 ) then\n      echo \"NCAR_NRDG: 0\" >> AGCM.rc\n    else\n      sed -i '/NCAR_NRDG:/c\\NCAR_NRDG: 0' AGCM.rc\n    endif\n  endif\nendif\n\nif (! -e tile.bin) then\n$GEOSBIN/binarytile.x tile.data tile.bin\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.2044\nContent: # Modify GAAS_GridComp_ExtData and Link REPLAY files\n     # ---------------------------------------------\n     /bin/mv -f GAAS_GridComp_ExtData.yaml GAAS_GridComp_ExtData.yaml.tmpl\n     cat GAAS_GridComp_ExtData.yaml.tmpl | sed -e \"s?das.aod_?chem/Y%y4/M%m2/${ANA_EXPID}.aod_?g\" > GAAS_GridComp_ExtData.yaml\n\n     /bin/mv -f GAAS_GridComp_ExtData.rc GAAS_GridComp_ExtData.rc.tmpl\n     cat GAAS_GridComp_ExtData.rc.tmpl | sed -e \"s?das.aod_?chem/Y%y4/M%m2/${ANA_EXPID}.aod_?g\" > GAAS_GridComp_ExtData.rc\n\n     /bin/ln -sf ${ANA_LOCATION}/chem .\n     /bin/ln -sf ${ANA_LOCATION}/${REPLAY_FILE_TYPE} .\n     /bin/ln -sf ${ANA_LOCATION}/${REPLAY_FILE09_TYPE} .\n\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.1739\nContent: endif # is TSE_TMPDIR defined\n\ncd $SCRDIR\n\n#######################################################################\n#                   Set Experiment Run Parameters\n#######################################################################\n\nset       NX  = `grep '^\\s*NX:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset       NY  = `grep '^\\s*NY:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_IM  = `grep '^\\s*AGCM_IM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_JM  = `grep '^\\s*AGCM_JM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_LM  = `grep '^\\s*AGCM_LM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_IM  = `grep '^\\s*OGCM\\.IM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_JM  = `grep '^\\s*OGCM\\.JM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n{{ COUPLED }} set  OGCM_LM  = `grep '^\\s*OGCM\\.LM:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NX  = `grep '^\\s*OGCM\\.NX:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NY  = `grep '^\\s*OGCM\\.NY:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n\n# Calculate number of cores/nodes for IOSERVER\n# --------------------------------------------\n\nset USE_IOSERVER      = {{ USE_IOSERVER }}\nset NUM_OSERVER_NODES = `grep '^\\s*IOSERVER_NODES:'  $HOMDIR/AGCM.rc | cut -d: -f2`\nset NUM_BACKEND_PES   = `grep '^\\s*NUM_BACKEND_PES:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.1726\nContent: {{ MP_TURN_OFF_WSUB_EXTDATA }}# 1MOM and GFDL microphysics do not use WSUB_CLIM\n{{ MP_TURN_OFF_WSUB_EXTDATA }}# -------------------------------------------------\nif ($EXTDATA2G_TRUE == 0 ) then\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/mv WSUB_ExtData.rc WSUB_ExtData.tmp\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}cat WSUB_ExtData.tmp | sed -e '/^WSUB_CLIM/ s#ExtData.*#/dev/null#' > WSUB_ExtData.rc\nelse\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/mv WSUB_ExtData.yaml WSUB_ExtData.tmp\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}cat WSUB_ExtData.tmp | sed -e '/collection:/ s#WSUB_SWclim.*#/dev/null#' > WSUB_ExtData.yaml\nendif\n{{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/rm WSUB_ExtData.tmp\n\n# Generate the complete ExtData.rc\n# --------------------------------\nif(-e ExtData.rc )    /bin/rm -f   ExtData.rc\nset  extdata_files = `/bin/ls -1 *_ExtData.rc`\n\n# Switch to MODIS v6.1 data after Nov 2021\nif( $EXTDATA2G_TRUE == 0 ) then\n   set MODIS_Transition_Date = 20211101\n   if ( ${EMISSIONS} == OPS_EMISSIONS && ${MODIS_Transition_Date} <= $nymdc ) then\n       cat $extdata_files | sed 's|\\(qfed2.emis_.*\\).006.|\\1.061.|g' > ExtData.rc\n   else\n   cat $extdata_files > ExtData.rc\n   endif\nendif\n\nif( $EXTDATA2G_TRUE == 1 ) then\n\n  $GEOSBIN/construct_extdata_yaml_list.py GEOS_ChemGridComp.rc\n  touch ExtData.rc\n\nendif\n"}}


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_RNaFgZYHRUWYf9Tnh8NfEA","name":"file_search","args":"{\"query\":\"HISTORY.rc template output collections diagnostics\"}","type":"tool_call","progress":1,"output":"File: gcm_run.txt\nAnchor: \\ue202turn0file0 (gcm_run.txt)\nRelevance: 0.3748\nContent: cd $SCRDIR\n/bin/rm -rf *\ncp -f  $EXPDIR/RC/* .\ncp     $EXPDIR/cap_restart .\ncp     $EXPDIR/linkbcs .\nif ($GIGATRAJ != \"\") then\n   cp   $EXPDIR/$GIGATRAJ .\nendif\ncp -f  $HOMDIR/*.rc .\ncp -f  $HOMDIR/*.nml .\ncp -f  $HOMDIR/*.yaml .\ncp     $GEOSBIN/bundleParser.py .\n\ncp -f  $HOMDIR/RC.ww3/mod_def.* .\ncp -f  $HOMDIR/RC.ww3/ww3*.nml .\n\ncat fvcore_layout.rc >> input.nml\nif (-z input.nml) then\n   echo \"try cat for input.nml again\"\n   cat fvcore_layout.rc >> input.nml\nendif\nif (-z input.nml) then\n   echo \"input.nml is zero-length\"\n   exit 0\nendif\n\n{{ MOM6 }}cp -f  $HOMDIR/MOM_input .\n{{ MOM6 }}cp -f  $HOMDIR/MOM_override .\n{{ CICE6 }}cp -f  $HOMDIR/ice_in .\n\nif( $GCMEMIP == TRUE ) then\n    cp -f  $EXPDIR/restarts/$RSTDATE/cap_restart .\n    cp -f  $EXPDIR/restarts/$RSTDATE/CAP.rc .\nendif\n\nset END_DATE  = `grep '^\\s*END_DATE:'     CAP.rc | cut -d: -f2`\nset NUM_SGMT  = `grep '^\\s*NUM_SGMT:'     CAP.rc | cut -d: -f2`\nset FSEGMENT  = `grep '^\\s*FCST_SEGMENT:' CAP.rc | cut -d: -f2`\nset USE_SHMEM = `grep '^\\s*USE_SHMEM:'    CAP.rc | cut -d: -f2`\n\n#######################################################################\n#              Create HISTORY Collection Directories\n#######################################################################\n\nset collections = ''\nforeach line (\"`cat HISTORY.rc`\")\n   set firstword  = `echo $line | awk '{print $1}'`\n   set firstchar  = `echo $firstword | cut -c1`\n   set secondword = `echo $line | awk '{print $2}'`\n\n   if ( $firstword == \"::\" ) goto done\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.3471\nContent: set TMPHIST = `mktemp`\n\n  # Check to see if the HISTORY template exists in the $ETCDIR\n  if( -f $ETCDIR/$HISTORY_TEMPLATE ) then\n     set check = TRUE\n     /bin/cp -f $ETCDIR/$HISTORY_TEMPLATE $TMPHIST\n  # else check if the file exists (assuming they sent in full path)\n  else if( -e $HISTORY_TEMPLATE ) then\n     set check = TRUE\n     /bin/cp -f $HISTORY_TEMPLATE $TMPHIST\n  else\n     echo \"Error: Could not find ${RED}${HISTORY_TEMPLATE}${RESET}\"\n     echo \"\"\n     set check = FALSE\n  endif\nend\n\necho \"\"\necho \"Using ${C2}${HISTORY_TEMPLATE}${CN}\"\n\n#######################################################################\n#                  Architecture Specific Variables\n#######################################################################\n\n@ MODEL_NPES = $NX * $NY\n\n# Calculate OSERVER nodes based on recommended algorithm\nif ( $DO_IOS == TRUE ) then\n\n   # In the calculations below, the weird bc-awk command is to round up the floating point calcs\n\n   # First we calculate the number of model nodes\n   set NUM_MODEL_NODES=`echo \"scale=6;($MODEL_NPES / $NCPUS_PER_NODE)\" | bc | awk 'function ceil(x, y){y=int(x); return(x>y?y+1:y)} {print ceil($1)}'`\n\n   # Next the number of frontend PEs is 10% of the model PEs\n   set NUM_FRONTEND_PES=`echo \"scale=6;($MODEL_NPES * 0.1)\" | bc | awk 'function ceil(x, y){y=int(x); return(x>y?y+1:y)} {print ceil($1)}'`\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.2991\nContent: if ( $SEAICE_NAME == \"CICE6\" ) then\n      /bin/cp ${ETCDIR}/CICE6/cice6_app/${OGCM_IM}x${OGCM_JM}/ice_in ${TMPOCEANDIR}\n      set FILES = \"$FILES ice_in \"\n   endif\n\n   /bin/cp ${GEOSDEF}/coupled_diagnostics/g5lib/plotocn.j ${TMPOCEANDIR}\n   /bin/cp ${GEOSDEF}/coupled_diagnostics/g5lib/confocn.py ${TMPOCEANDIR}/__init__.py\n\nset FILES = \"$FILES      \\\n             input.nml   \\\n             diag_table  \\\n             plotocn.j   \\\n             __init__.py\"\n\nset FILES = `echo $FILES`\nendif\n\nset FILES = \"$FILES \\\n             fvcore_layout.rc\"\nset FILES = `echo $FILES`\n\necho \" \"\n\n# Operate on files in ETCDIR\n\nforeach FILE ($FILES)\n\n   /bin/rm -f $HOMDIR/tmpfile\n   /bin/rm -f $HOMDIR/$FILE\n\n   if ( $FILE == \"HISTORY.rc.tmpl\" ) then\n      cat            $TMPHIST > $HOMDIR/tmpfile\n   else if ( -e $BINDIR/$FILE ) then\n      cat       $BINDIR/$FILE > $HOMDIR/tmpfile\n   else if ( -e $ETCDIR/$FILE ) then\n      cat       $ETCDIR/$FILE > $HOMDIR/tmpfile\n   else if ( -e $TMPOCEANDIR/$FILE ) then\n      cat       $TMPOCEANDIR/$FILE > $HOMDIR/tmpfile\n   else\n      echo \"ERROR! Cannot find $FILE in $BINDIR or $ETCDIR!\"\n      exit 2\n   endif\n\n   sed -f $HOMDIR/sedfile $HOMDIR/tmpfile > $HOMDIR/$FILE\n\n   echo \"Creating ${C1}${FILE}${CN} for Experiment: $EXPID \"\n   chmod 755 $HOMDIR/$FILE\n\nend\n\n/bin/rm -f $HOMDIR/SETENV.commands\n\n/bin/rm -f $TMPHIST\n\necho $HOMDIR > $EXPDIR/.HOMDIR\necho \" \"\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.2691\nContent: ASKHB:\necho \"Enter ${C1}HEARTBEAT_DT${CN} to use\"\necho \"   ${C2}1. Hit ENTER to use the recommended default of ${DT} ${CN}\"\necho \"   ${C2}2. Type an integer (in seconds) to overide the default value ${CN}\"\n\nset    HEARTBEAT =  $<\nif(  .$HEARTBEAT == . ) then\n   set HEARTBEAT =  $DT\nelse\n   set HEARTBEAT = `echo $HEARTBEAT | awk '{print ($0+0)}'`\n   if ( ! $HEARTBEAT > 0 ) then\n      echo\n      echo \"${C1}HEARTBEAT${CN} must be a valid integer using one of the options below!\"\n      goto ASKHB\n   endif\nendif\n\nset DT = $HEARTBEAT\n\n# For now, in a coupled run, the ocean model must have the same time step as the atmosphere\nif( \"$OGCM\" == \"TRUE\" ) then\n   set OCEAN_DT = $HEARTBEAT\nendif\n\n#######################################################################\n#                    Create Desired HISTORY template\n#######################################################################\n\nonintr TRAP\n\n    set check =  FALSE\nwhile( $check == FALSE )\n\n  echo \"Enter the filename of the ${C1}HISTORY template${CN} to use\"\n  echo \"-----------------------------------------------------------\"\n  echo \"As ${OCNMODEL} was chosen, the default HISTORY Template is ${C2}${DEFAULT_HISTORY_TEMPLATE}${CN}\"\n  echo \"  1. Hit ENTER to use the default HISTORY template (${C2}${DEFAULT_HISTORY_TEMPLATE}${CN}) or\"\n  echo \"  2. Type the full path of the HISTORY template to use\"\n\n  set   HISTORY_TEMPLATE  = $<\n  if( .$HISTORY_TEMPLATE == . ) then\n     set HISTORY_TEMPLATE = ${DEFAULT_HISTORY_TEMPLATE}\n  endif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file4 (gcm_run.txt)\nRelevance: 0.2681\nContent: {{ GCMRUN_CATCHCN }}set LSM_CHOICE = `grep LSM_CHOICE:  AGCM.rc | cut -d':' -f2`\n{{ GCMRUN_CATCHCN }}if ($LSM_CHOICE == 2) then\n{{ GCMRUN_CATCHCN }}  grep -v \"'CNFROOTC'\" HISTORY.rc > Hist_tmp.rc && mv Hist_tmp.rc HISTORY.rc\n{{ GCMRUN_CATCHCN }}endif\n#######################################################################\n#                  Setup executable\n#######################################################################\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file5 (gcm_setup.txt)\nRelevance: 0.2270\nContent: /bin/rm -f $HOMDIR/SETENV.commands\n\n/bin/rm -f $TMPHIST\n\necho $HOMDIR > $EXPDIR/.HOMDIR\necho \" \"\n\n#######################################################################\n#                 Produce Final script and .rc files\n#######################################################################\n\n# Comment or UN-Comment RESTARTS based on EXP Configuration\n# ---------------------------------------------------------\nset LH2O       = FALSE\nset LMAM       = FALSE\nset LCARMA     = FALSE\nset LGMICHEM   = FALSE\nset LSTRATCHEM = FALSE\n\nset RSNAMES = \"LH2O LMAM LCARMA LGMICHEM LSTRATCHEM\"\nset RSTYPES = \"INTERNAL IMPORT\"\n\nset FILE = AGCM.rc.tmpl\n\nif( -e $HOMDIR/$FILE ) set LOCDIR = $HOMDIR\nif( -e $EXPDIR/$FILE ) set LOCDIR = $EXPDIR\n\nforeach rsname ($RSNAMES)\n   set  name = `echo $rsname | cut -b2-`\n   set  test = `eval echo \\$$rsname`\n   if( $test == FALSE ) then\n       foreach type ($RSTYPES)\n          set  string = ${name}_${type}\n          sed -i -e \"s/${string}/#${string}/g\" $LOCDIR/$FILE\n       end\n   endif\nend\n\n\n# Delete or Enable EXP Configuration Variables\n# --------------------------------------------\n    set FILES = \"AGCM.rc.tmpl gcm_run.j gcm_forecast.tmpl gcm_forecast.setup HISTORY.rc.tmpl gcm_regress.j gcm_post.j gcm_emip.setup gcm_plot.tmpl linkbcs.tmpl\"\nforeach FILE ($FILES)\n\nif( -e $HOMDIR/$FILE ) set LOCDIR = $HOMDIR\nif( -e $EXPDIR/$FILE ) set LOCDIR = $EXPDIR\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file6 (gcm_setup.txt)\nRelevance: 0.2174\nContent: else\n\n   set  GOCART          = \"#\"\n   set  HIST_GOCART     = \"#DELETE\"\n\nendif\n\n# Emission Files\n# --------------\nEMISSIONS:\n     set   EMISSIONS = ''\n     echo \"Enter the GOCART ${C1}Emission Files${CN} to use: ${C2}AMIP${CN} (Default) or ${C2}OPS${CN}:\"\n     set   EMISSIONS = $<\n     if( .$EMISSIONS == . ) then\n     set   EMISSIONS = AMIP\n     else\n     set   EMISSIONS = `echo   $EMISSIONS | tr \"[:lower:]\" \"[:upper:]\"`\n     if(  $EMISSIONS != OPS & $EMISSIONS != AMIP) then\n     echo\n     echo \"${C1}Emission Files${CN} must be equal to:  ${C2}AMIP${CN} or ${C2}OPS${CN}!\"\n     goto EMISSIONS\n     else\n     echo\n     endif\n     endif\n\n     set EMISSIONS = ${EMISSIONS}_EMISSIONS\n\n     # Fix up the linkbcs species.data\n     # NOTE: If OPS is selected, EMISSIONS is blanked\n     if(  $EMISSIONS == OPS_EMISSIONS ) then\n        set OPS_SPECIES = ''\n        set PCHEM_CLIM_YEARS = 1\n        set OX_RELAXTIME = 0.00\n     else\n        set MERRA2OX_SPECIES = ''\n        set PCHEM_CLIM_YEARS = 39\n        set OX_RELAXTIME = 259200.\n     endif\n\nendif # DATA_ATMOS\n\n# RATS Provider\n# -------------\nset  RATS_PROVIDER   = PCHEM\n\n# Additional RATS settings for specific GHGs\n# ------------------------------------------\nset CH4_PROVIDER     = none\nset CO2_PROVIDER     = none\n\n#######################################################################\n#                  Confirm HEARTBEAT time for the model\n#######################################################################\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.2159\nContent: if ( $firstword == \"::\" ) goto done\n\n   if ( $firstchar != \"#\" ) then\n      set collection  = `echo $firstword | sed -e \"s/'//g\"`\n      set collections = `echo $collections $collection`\n      if ( $secondword == :: ) goto done\n   endif\n\n   if ( $firstword == COLLECTIONS: ) then\n      set collections = `echo $secondword | sed -e \"s/'//g\"`\n   endif\nend\n\ndone:\n   foreach collection ( $collections )\n      if (! -e $EXPDIR/$collection )         mkdir $EXPDIR/$collection\n      if (! -e $EXPDIR/holding/$collection ) mkdir $EXPDIR/holding/$collection\n   end\n\n#######################################################################\n#                        Link Boundary Datasets\n#######################################################################\nsetenv BCSDIR    {{ BCSDIR }}\n{{ DATAOCEAN }}setenv SSTDIR    {{ SSTDIR }}\nsetenv BCRSLV    {{ ATMOStag }}_{{ OCEANtag }}\n{{ MOM5 }}setenv SSTDIR  {{ COUPLEDIR }}/SST/MERRA2/${OGCM_IM}x${OGCM_JM}/v1\n{{ MOM6 }}setenv SSTDIR  {{ COUPLEDIR }}/SST/MERRA2/${OGCM_IM}x${OGCM_JM}/v1\n\n#this is hard-wired for NAS for now - should make it more general\n{{ DATAOCEAN }}setenv BCTAG `basename $BCSDIR`\n{{ COUPLED }}setenv BCTAG `basename {{ COUPLEDIR }}/{{ OCNMODEL }}/${OGCM_IM}x${OGCM_JM}`\nsetenv EMISSIONS {{ EMISSIONS }}\nchmod +x linkbcs\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.2064\nContent: {{ MP_TURN_OFF_WSUB_EXTDATA }}# 1MOM and GFDL microphysics do not use WSUB_CLIM\n{{ MP_TURN_OFF_WSUB_EXTDATA }}# -------------------------------------------------\nif ($EXTDATA2G_TRUE == 0 ) then\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/mv WSUB_ExtData.rc WSUB_ExtData.tmp\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}cat WSUB_ExtData.tmp | sed -e '/^WSUB_CLIM/ s#ExtData.*#/dev/null#' > WSUB_ExtData.rc\nelse\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/mv WSUB_ExtData.yaml WSUB_ExtData.tmp\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}cat WSUB_ExtData.tmp | sed -e '/collection:/ s#WSUB_SWclim.*#/dev/null#' > WSUB_ExtData.yaml\nendif\n{{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/rm WSUB_ExtData.tmp\n\n# Generate the complete ExtData.rc\n# --------------------------------\nif(-e ExtData.rc )    /bin/rm -f   ExtData.rc\nset  extdata_files = `/bin/ls -1 *_ExtData.rc`\n\n# Switch to MODIS v6.1 data after Nov 2021\nif( $EXTDATA2G_TRUE == 0 ) then\n   set MODIS_Transition_Date = 20211101\n   if ( ${EMISSIONS} == OPS_EMISSIONS && ${MODIS_Transition_Date} <= $nymdc ) then\n       cat $extdata_files | sed 's|\\(qfed2.emis_.*\\).006.|\\1.061.|g' > ExtData.rc\n   else\n   cat $extdata_files > ExtData.rc\n   endif\nendif\n\nif( $EXTDATA2G_TRUE == 1 ) then\n\n  $GEOSBIN/construct_extdata_yaml_list.py GEOS_ChemGridComp.rc\n  touch ExtData.rc\n\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.2060\nContent: # TAR ARCHIVED RESTARTS\n# ---------------------\ncd $EXPDIR/restarts\nif( $FSEGMENT == 00000000 ) then\n        {{ DATAOCEAN }} tar cf  restarts.${edate}.tar $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.*\n        {{ COUPLED }} tar cvf  restarts.${edate}.tar $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.* RESTART.${edate}\n     /bin/rm -rf `/bin/ls -d -1     $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.*`\n        {{ COUPLED }} /bin/rm -rf RESTART.${edate}\nendif\n\n\n#######################################################################\n#               Move HISTORY Files to Holding Directory\n#######################################################################\n\n# Move current files to /holding\n# ------------------------------\ncd $SCRDIR\nforeach collection ( $collections )\n   /bin/mv `/bin/ls -1 *.${collection}.*` $EXPDIR/holding/$collection\nend\n"}}


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_wV-2tr4RT06SSp4mSbJH-Q","name":"file_search","args":"{\"query\":\"copy RC files templates ETCDIR BINDIR install etc\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.5356\nContent: # Some files are specific to MOM6\nif ( \"$OCNMODEL\" == \"MOM6\" ) then\ncat >> $FILES_TO_PROCESS << EOF\nHOMDIR/MOM_override\nHOMDIR/MOM_input\nHOMDIR/data_table\nEOF\nendif\n\nif ( \"$SEAICEMODEL\" == \"CICE6\" ) then\ncat >> $FILES_TO_PROCESS << EOF\nHOMDIR/ice_in\nEOF\nendif\n\nendif\n\ncat >> $FILES_TO_PROCESS << EOF\nHOMDIR/fvcore_layout.rc\nEOF\n\n# ------------------------------------------------\n# Create two sets of files so we can copy from one\n# directory to another.\n# ------------------------------------------------\n\n# Then alter them\n# ---------------\n\nsed -e \"/^EXPDIR/ s#EXPDIR#$OLDEXPDIR#\" \\\n    -e \"/^HOMDIR/ s#HOMDIR#$OLDHOMDIR#\"   $FILES_TO_PROCESS > $OLDEXPFILES\n\nsed -e \"/^EXPDIR/ s#EXPDIR#$NEWEXPDIR#\" \\\n    -e \"/^HOMDIR/ s#HOMDIR#$NEWHOMDIR#\"   $FILES_TO_PROCESS > $NEWEXPFILES\n\n# -----------------------------------------\n# Now, use paste to join these two files...\n# ...add a cp in front of the lines.\n# -----------------------------------------\n\npaste $OLDEXPFILES $NEWEXPFILES | sed -e \"s/.*/cp -a &/\" > $COPYSCRIPT\n\n# ------------------------\n# Make the new directories\n# ------------------------\n\nforeach file (`cat $NEWEXPFILES`)\n   set dir=`dirname $file`\n   /bin/mkdir -p $dir\nend\n\n# -------------------\n# Run the copy script\n# -------------------\n\nsh $COPYSCRIPT\n\n# ----------------------------------------------------\n# Create or copy over files that don't need processing\n# ----------------------------------------------------\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.4763\nContent: if ( $SEAICE_NAME == \"CICE6\" ) then\n      /bin/cp ${ETCDIR}/CICE6/cice6_app/${OGCM_IM}x${OGCM_JM}/ice_in ${TMPOCEANDIR}\n      set FILES = \"$FILES ice_in \"\n   endif\n\n   /bin/cp ${GEOSDEF}/coupled_diagnostics/g5lib/plotocn.j ${TMPOCEANDIR}\n   /bin/cp ${GEOSDEF}/coupled_diagnostics/g5lib/confocn.py ${TMPOCEANDIR}/__init__.py\n\nset FILES = \"$FILES      \\\n             input.nml   \\\n             diag_table  \\\n             plotocn.j   \\\n             __init__.py\"\n\nset FILES = `echo $FILES`\nendif\n\nset FILES = \"$FILES \\\n             fvcore_layout.rc\"\nset FILES = `echo $FILES`\n\necho \" \"\n\n# Operate on files in ETCDIR\n\nforeach FILE ($FILES)\n\n   /bin/rm -f $HOMDIR/tmpfile\n   /bin/rm -f $HOMDIR/$FILE\n\n   if ( $FILE == \"HISTORY.rc.tmpl\" ) then\n      cat            $TMPHIST > $HOMDIR/tmpfile\n   else if ( -e $BINDIR/$FILE ) then\n      cat       $BINDIR/$FILE > $HOMDIR/tmpfile\n   else if ( -e $ETCDIR/$FILE ) then\n      cat       $ETCDIR/$FILE > $HOMDIR/tmpfile\n   else if ( -e $TMPOCEANDIR/$FILE ) then\n      cat       $TMPOCEANDIR/$FILE > $HOMDIR/tmpfile\n   else\n      echo \"ERROR! Cannot find $FILE in $BINDIR or $ETCDIR!\"\n      exit 2\n   endif\n\n   sed -f $HOMDIR/sedfile $HOMDIR/tmpfile > $HOMDIR/$FILE\n\n   echo \"Creating ${C1}${FILE}${CN} for Experiment: $EXPID \"\n   chmod 755 $HOMDIR/$FILE\n\nend\n\n/bin/rm -f $HOMDIR/SETENV.commands\n\n/bin/rm -f $TMPHIST\n\necho $HOMDIR > $EXPDIR/.HOMDIR\necho \" \"\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file2 (gcm_run.txt)\nRelevance: 0.4658\nContent: cd $SCRDIR\n/bin/rm -rf *\ncp -f  $EXPDIR/RC/* .\ncp     $EXPDIR/cap_restart .\ncp     $EXPDIR/linkbcs .\nif ($GIGATRAJ != \"\") then\n   cp   $EXPDIR/$GIGATRAJ .\nendif\ncp -f  $HOMDIR/*.rc .\ncp -f  $HOMDIR/*.nml .\ncp -f  $HOMDIR/*.yaml .\ncp     $GEOSBIN/bundleParser.py .\n\ncp -f  $HOMDIR/RC.ww3/mod_def.* .\ncp -f  $HOMDIR/RC.ww3/ww3*.nml .\n\ncat fvcore_layout.rc >> input.nml\nif (-z input.nml) then\n   echo \"try cat for input.nml again\"\n   cat fvcore_layout.rc >> input.nml\nendif\nif (-z input.nml) then\n   echo \"input.nml is zero-length\"\n   exit 0\nendif\n\n{{ MOM6 }}cp -f  $HOMDIR/MOM_input .\n{{ MOM6 }}cp -f  $HOMDIR/MOM_override .\n{{ CICE6 }}cp -f  $HOMDIR/ice_in .\n\nif( $GCMEMIP == TRUE ) then\n    cp -f  $EXPDIR/restarts/$RSTDATE/cap_restart .\n    cp -f  $EXPDIR/restarts/$RSTDATE/CAP.rc .\nendif\n\nset END_DATE  = `grep '^\\s*END_DATE:'     CAP.rc | cut -d: -f2`\nset NUM_SGMT  = `grep '^\\s*NUM_SGMT:'     CAP.rc | cut -d: -f2`\nset FSEGMENT  = `grep '^\\s*FCST_SEGMENT:' CAP.rc | cut -d: -f2`\nset USE_SHMEM = `grep '^\\s*USE_SHMEM:'    CAP.rc | cut -d: -f2`\n\n#######################################################################\n#              Create HISTORY Collection Directories\n#######################################################################\n\nset collections = ''\nforeach line (\"`cat HISTORY.rc`\")\n   set firstword  = `echo $line | awk '{print $1}'`\n   set firstchar  = `echo $firstword | cut -c1`\n   set secondword = `echo $line | awk '{print $2}'`\n\n   if ( $firstword == \"::\" ) goto done\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.4342\nContent: if( $OGCM == TRUE ) if(! -e $EXPDIR/RESTART ) mkdir -p $EXPDIR/RESTART\n\n\n# Rename and Move Files to Relevant Experiment Work Sub-Directories\n# -----------------------------------------------------------------\n/bin/mv $HOMDIR/gcm_post.j          $EXPDIR/post\n/bin/mv $HOMDIR/gcm_plot.tmpl       $EXPDIR/plot\n/bin/mv $HOMDIR/gcm_quickplot.csh   $EXPDIR/plot\n/bin/mv $HOMDIR/gcm_moveplot.j      $EXPDIR/plot\n/bin/mv $HOMDIR/gcm_archive.j       $EXPDIR/archive\n/bin/mv $HOMDIR/gcm_regress.j       $EXPDIR/regress\n/bin/mv $HOMDIR/gcm_forecast.tmpl   $EXPDIR/forecasts\n/bin/mv $HOMDIR/gcm_forecast.setup  $EXPDIR/forecasts\n/bin/cp $GEOSUTIL/post/plot.rc      $EXPDIR/plot\n/bin/cp $GEOSUTIL/post/post.rc      $EXPDIR/post\n/bin/mv $HOMDIR/linkbcs.tmpl        $EXPDIR/linkbcs\n\n/bin/mv $HOMDIR/CAP.rc.tmpl         $HOMDIR/CAP.rc\n/bin/mv $HOMDIR/AGCM.rc.tmpl        $HOMDIR/AGCM.rc\n/bin/mv $HOMDIR/HISTORY.rc.tmpl     $HOMDIR/HISTORY.rc\n\nif( $OGCM == TRUE  & \"$OCNMODEL\" != \"MIT\" ) /bin/mv $HOMDIR/plotocn.j       $EXPDIR/plot\n\n#######################################################################\n#       Modify RC Directory for LM and GOCART.data/GOCART Options\n#######################################################################\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.4008\nContent: if( -e $HOME/.GROUProot ) /bin/rm $HOME/.GROUProot\necho $GROUP > $HOME/.GROUProot\n\n#######################################################################\n#      Copy Model Executable and RC Files to Experiment Directory\n#######################################################################\n\nmkdir -p  $EXPDIR/RC\n\n# Copy over all files and subdirs in install/etc, keeping symlinks\ncp -RP $GEOSDIR/etc/* $EXPDIR/RC\n\n# Remove templated files in RC as they are unneeded and confusing for experiments\nrm -f $EXPDIR/RC/*.tmpl\nrm -f $EXPDIR/RC/fvcore_layout.rc\n\n# Copy or link GEOSgcm.x if USING_SINGULARITY is FALSE\nif ( $USING_SINGULARITY == FALSE ) then\n   if ( $LINKX == \"TRUE\" ) then\n      if ( -e $GEOSBIN/GEOSgcm.x ) ln -s $GEOSBIN/GEOSgcm.x $EXPDIR\n   else\n      if ( -e $GEOSBIN/GEOSgcm.x ) cp $GEOSBIN/GEOSgcm.x $EXPDIR\n   endif\n\n   # Set a couple variables for sed'ing out bits of the run script\n   set SINGULARITY_BUILD = \"#DELETE\"\n   set NATIVE_BUILD = \"\"\nelse\n   # Set a couple variables for sed'ing out bits of the run script\n   set SINGULARITY_BUILD = \"\"\n   set NATIVE_BUILD = \"#DELETE\"\nendif\n\n#######################################################################\n#               Set Recommended MPI Stack Settings\n#######################################################################\n\n# By default do not write restarts by oserver\nset RESTART_BY_OSERVER = NO\n\n/bin/rm -f $HOMDIR/SETENV.commands\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file5 (gcm_setup.txt)\nRelevance: 0.3872\nContent: EOF\n\nset FILES = \"gcm_run.j          \\\n             gcm_post.j         \\\n             gcm_archive.j      \\\n             gcm_regress.j      \\\n             gcm_plot.tmpl      \\\n             gcm_quickplot.csh  \\\n             gcm_moveplot.j     \\\n             gcm_forecast.tmpl  \\\n             gcm_forecast.setup \\\n             gcm_emip.setup     \\\n             CAP.rc.tmpl        \\\n             AGCM.rc.tmpl       \\\n             HISTORY.rc.tmpl    \\\n             logging.yaml       \\\n             linkbcs.tmpl       \"\nset FILES = `echo $FILES`\n\n# We need to make a temporary directory for these files as\n# other users might not be able to copy into the install/bin\n# directory where this is running\n\nset TMPOCEANDIR = `mktemp -d`\n\nif( $OGCM == TRUE & \"$OCNMODEL\" != \"MIT\" ) then\n   if ( $OCEAN_NAME == \"MOM\" ) then\n      /bin/cp ${ETCDIR}/MOM5/geos5/${OGCM_IM}x${OGCM_JM}/INPUT/input.nml ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM5/geos5/${OGCM_IM}x${OGCM_JM}/INPUT/*table ${TMPOCEANDIR}\n      set FILES = \"$FILES field_table \"\n   else if ( $OCEAN_NAME == \"MOM6\" ) then\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/MOM_input ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/MOM_override ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/input.nml ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/*table ${TMPOCEANDIR}\n      set FILES = \"$FILES MOM_input MOM_override data_table \"\n   endif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.3686\nContent: # WGCM runtime parameters\n# -----------------------\nset USE_WAVES = `grep '^\\s*USE_WAVES:' AGCM.rc| cut -d: -f2`\nset wavemodel = `cat WGCM.rc | grep \"wave_model:\" | cut -d \"#\" -f1 | cut -d \":\" -f 2 | sed 's/\\s//g'`\nset wavewatch = 0\nif (($USE_WAVES != 0) && ($wavemodel == \"WW3\") ) set wavewatch = 1\n\n# Copy Restarts to Scratch Directory\n# ----------------------------------\nif( $GCMEMIP == TRUE ) then\n    foreach rst ( $rst_file_names $monthly_chk_names )\n      if(-e $EXPDIR/restarts/$RSTDATE/$rst ) cp $EXPDIR/restarts/$RSTDATE/$rst . &\n    end\nelse\n    foreach rst ( $rst_file_names $monthly_chk_names )\n      if(-e $EXPDIR/$rst ) cp $EXPDIR/$rst . &\n    end\n\n    # WW3 restart file\n    if( $wavewatch ) then\n        set rst_ww3 = \"restart.ww3\"\n        if(-e $EXPDIR/${rst_ww3} ) /bin/cp $EXPDIR/${rst_ww3} . &\n    endif\nendif\nwait\n\n{{ COUPLED }} /bin/mkdir INPUT\n{{ COUPLED }} cp $EXPDIR/RESTART/* INPUT\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.3631\nContent: set  chk_type = `ls -1 regrid.catch*_internal_rst.${year}${month}${day}_21z.nc4 | xargs /usr/bin/file -Lb --mime-type `\nif( \"$chk_type\" =~ \"application/octet-stream\" ) set ext = bin\nif( \"$chk_type\" =~ \"application/x-hdf\"        ) set ext = nc4\n\n$GEOSBIN/stripname regrid.\n$GEOSBIN/stripname .${year}${month}${day}_21z.$ext\n\n# Create CAP.rc and cap_restart\n# -----------------------------\nset   nymd = ${year}${month}${day}\nset   nhms = 210000\necho $nymd $nhms > cap_restart\n\nset curmonth = $month\n      @ count = 0\nwhile( $count < 4 )\n       set date  = `$GEOSBIN/tick $nymd $nhms 86400`\n       set nymd  =  $date[1]\n       set nhms  =  $date[2]\n       set year  = `echo $nymd | cut -c1-4`\n       set month = `echo $nymd | cut -c5-6`\n       if( $curmonth != $month ) then\n        set curmonth  = $month\n             @ count  = $count + 1\n       endif\nend\nset oldstring =  `grep '^\\s*END_DATE:' CAP.rc`\nset newstring =  \"END_DATE: ${year}${month}01 210000\"\n/bin/mv CAP.rc CAP.tmp\ncat CAP.tmp | sed -e \"s?$oldstring?$newstring?g\" > CAP.rc\n/bin/rm CAP.tmp\n\nendif\n\nset GIGATRAJ  = `grep '^\\s*GIGATRAJ_PARCELS_FILE:'     AGCM.rc | cut -d: -f2`\n\n#######################################################################\n#   Move to Scratch Directory and Copy RC Files from Home Directory\n#######################################################################\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.3582\nContent: {{ COUPLED }} /bin/mkdir INPUT\n{{ COUPLED }} cp $EXPDIR/RESTART/* INPUT\n\n# Copy and Tar Initial Restarts to Restarts Directory\n# ---------------------------------------------------\nset edate = e`cat cap_restart | cut -c1-8`_`cat cap_restart | cut -c10-11`z\nset numrs = `/bin/ls -1 ${EXPDIR}/restarts/*${edate}* | wc -l`\nif($numrs == 0) then\n   foreach rst ( $rst_file_names )\n      if( -e $rst & ! -e ${EXPDIR}/restarts/$EXPID.${rst}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV} ) then\n            cp $rst ${EXPDIR}/restarts/$EXPID.${rst}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV} &\n      endif\n   end\n   wait\n{{ COUPLED }}    cp -r $EXPDIR/RESTART ${EXPDIR}/restarts/RESTART.${edate}\n   # WW3 restart file\n   if( $wavewatch ) then\n       set rst_ww3 = \"restart.ww3\"\n       if( -e ${rst_ww3} ) cp ${rst_ww3}  ${EXPDIR}/restarts/$EXPID.${rst_ww3}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}\n   endif\n   cd $EXPDIR/restarts\n      {{ DATAOCEAN }} tar cf  restarts.${edate}.tar $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}\n      {{ COUPLED }} tar cvf  restarts.${edate}.tar $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV} RESTART.${edate}\n     /bin/rm -rf `/bin/ls -d -1     $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}`\n     {{ COUPLED }} /bin/rm -rf RESTART.${edate}\n   cd $SCRDIR\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.3182\nContent: # Copy Renamed Final Checkpoints to RESTARTS directory\n# ----------------------------------------------------\n    set  restarts = `/bin/ls -1 $EXPID.*_rst.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.*`\nforeach  restart ($restarts)\ncp $restart ${EXPDIR}/restarts &\nend\nwait\n\n# Remove EXPID from RESTART name\n# ------------------------------\n    set  restarts = `/bin/ls -1 $EXPID.*_rst.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.*`\nforeach  restart ($restarts)\n$GEOSBIN/stripname $EXPID. '' $restart\nend\n\n# Remove DATE and VERSION Stamps from RESTART name\n# ------------------------------------------------\n    set  restarts = `/bin/ls -1 *_rst.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.*`\nforeach  restart ($restarts)\n$GEOSBIN/stripname .${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.\\* '' $restart\nend\n\n# WW3 restarts - assumes that there is at least one NEW restart file\n# ------------------------------------------------------------------\nif( $wavewatch ) then\n\n    set ww3checkpoint  = `/bin/ls -1 restart[0-9][0-9][0-9].ww3 | sort -n | tail -n 1`\n    set rst_ww3 = \"restart.ww3\"\n    if ( $#ww3checkpoint != 0 ) /bin/mv -f $ww3checkpoint $rst_ww3\n    cp $rst_ww3 ${EXPDIR}/restarts/$EXPID.${rst_ww3}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.bin\n\n    # remove intermediate restarts\n    set ww3checkpoint  = `/bin/ls -1 restart[0-9][0-9][0-9].ww3 | sort -n | tail -n 1`\n    if ( $#ww3checkpoint != 0 ) /bin/rm  ./restart[0-9][0-9][0-9].ww3\nendif\n"}}


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_RJnHKsgATW2Vsc7mbzPK6g","name":"file_search","args":"{\"query\":\"set_resolution_params source call external script\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.3811\nContent: # Set Default Readers and Writers\n# -------------------------------\n     set NUM_READERS = 1\n     set NUM_WRITERS = 1\n\n# Set default CONVPAR_OPTION to GF\n# (set to NONE at C2880 and C5760)\n# --------------------------------\n     set CONVPAR_OPTION = GF\n\n# Default Run Parameters\n# ----------------------\nsource $BINDIR/set_resolution_params.csh $AGCM_IM $CLDMICRO $OGCM $OCNMODEL\n\nset OGCM_IS_FCST = 0\nset FVCUBED         = \"\"\nset AGCM_GRIDNAME   = \"PE${AGCM_IM}x${AGCM_JM}-CF\"\nif( ${OGRIDTYP} == 'CF' ) then\n   set OGCM_GRIDNAME   = \"OC${OGCM_IM}x${OGCM_JM}-${OGRIDTYP}\"\nelse\n    if( \"$OCNMODEL\" == \"MIT\" ) then\n        set OGCM_GRIDNAME   = \"${OGRIDTYP}${OGCM_IM}x${OGCM_JM}-${OGRIDTYP}\"\n    else\n        set OGCM_GRIDNAME   = \"PE${OGCM_IM}x${OGCM_JM}-${OGRIDTYP}\"\n    endif\nendif\nset BCSRES          = \"${ATMOS_RES}_${OCEAN_RES}\"\nset RES_DATELINE    = '${AGCM_IM}x${AGCM_JM}'\nset TILEDATA        = \"${ATMOS_RES}_${OCEAN_RES}_Pfafstetter.til\"\nset TILEBIN         = \"${ATMOS_RES}_${OCEAN_RES}_Pfafstetter.TIL\"\nif( $HIST_IM >= $OGCM_IM ) then\n   set INTERPOLATE_SST = 1\nelse\n   set INTERPOLATE_SST = 0\nendif\n\nset BEG_DATE =  '18910301 000000'\nset END_DATE =  '29990302 210000'\nset JOB_SGMT = \"$JOB_SGMT 000000\"\n\n#######################################################################\n#           Setting for Microphysics                                  #\n#######################################################################\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.3136\nContent: if( $HRCODE != 'c12'   & \\\n    $HRCODE != 'c24'   & \\\n    $HRCODE != 'c48'   & \\\n    $HRCODE != 'c90'   & \\\n    $HRCODE != 'c180'  & \\\n    $HRCODE != 'c360'  & \\\n    $HRCODE != 'c720'  & \\\n    $HRCODE != 'c1120' & \\\n    $HRCODE != 'c1440' & \\\n    $HRCODE != 'c2880' & \\\n    $HRCODE != 'c5760' & \\\n    $HRCODE != 'c270'  & \\\n    $HRCODE != 'c540'  & \\\n    $HRCODE != 'c1080' & \\\n    $HRCODE != 'c1536' & \\\n    $HRCODE != 'c2160' ) goto HRCODE\n\nset Resolution = $HRCODE\n\nset DYCORE  = FV3\nset AGCM_NF = 6\nset GRID_TYPE = \"Cubed-Sphere\"\nif (`echo $Resolution[1] | cut -b1` == \"c\" ) then\n   set  AGCM_IM = $Resolution[1]\nelse\n   set  AGCM_IM = \"c$Resolution[1]\"\nendif\n\n# We make a variable here so we can easily discriminate for CS ocean support below\nif ( $AGCM_IM == 'c12' || $AGCM_IM == 'c24' || $AGCM_IM == 'c48' ) then\n   set LOW_ATM_RES = TRUE\nelse\n   set LOW_ATM_RES = FALSE\nendif\n\n# These are superfluous for GCM, but needed for SCM (considered latlon)\nset LATLON_AGCM = \"#DELETE\"\nset CUBE_AGCM = \"\"\n\necho \"Enter the Atmospheric Model ${C1}Vertical Resolution${CN}: ${C2}LM${CN} (Default: 181)\"\nset   AGCM_LM = $<\nif( .$AGCM_LM == . ) then\n  set AGCM_LM = 181\nendif\n\n\n#######################################################################\n#                 Choose microphysics option\n#######################################################################\n\nASKMP:\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.2828\nContent: set LATLON_OGCM = \"\"\n        set CUBE_OGCM = \"#DELETE\"\n        set OSTIA    = \"\"\n        set DATAOCEAN = \"\"\n    endif\n    if( $HRCODE == 'o3' ) then\n        set Resolution = `echo 2880 1440`\n        set OGCM_IM  = $Resolution[1]\n        set OGCM_JM  = $Resolution[2]\n        set OGCM_GRID_TYPE = LatLon\n        set OGCM_NF = 1\n        set LATLON_OGCM = \"\"\n        set CUBE_OGCM = \"#DELETE\"\n        set OCEAN_TAG = Ostia\n        set SSTNAME  = OSTIA_REYNOLDS\n        set OCEANOUT = \"2880x1440\"\n        set SSTFILE  = dataoceanfile_OSTIA_REYNOLDS_SST.${OGCM_IM}x${OGCM_JM}.\\${YEAR}.data\n        set ICEFILE  = dataoceanfile_OSTIA_REYNOLDS_ICE.${OGCM_IM}x${OGCM_JM}.\\${YEAR}.data\n        set KPARFILE = SEAWIFS_KPAR_mon_clim.${OGCM_IM}x${OGCM_JM}\n        set OGRIDTYP = \"DE\"\n        set OSTIA    = \"\"\n        set DATAOCEAN = \"\"\n    endif\n    if( $HRCODE == 'cs' ) then\n        if( $LOW_ATM_RES == 'TRUE') then\n             echo \"Error: Cubed-Sphere Ocean with ${AGCM_IM} not currently supported. Must be c90 or higher\"\n             exit 7\n        endif\n        set OGCM_IM  = `echo $AGCM_IM | cut -b2-`\n        set OGCM_JM  = `expr $OGCM_IM \\* 6`\n        set Resolution = `echo $OGCM_IM $OGCM_JM`\n        set OGCM_IM  = $Resolution[1]\n        set OGCM_JM  = $Resolution[2]\n        set OGCM_GRID_TYPE = Cubed-Sphere\n        set OGCM_NF = 6\n        set LATLON_OGCM = \"#DELETE\"\n        set CUBE_OGCM = \"\"\n        set DATAOCEAN = \"#DELETE\"\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file3 (gcm_run.txt)\nRelevance: 0.2736\nContent: endif # is TSE_TMPDIR defined\n\ncd $SCRDIR\n\n#######################################################################\n#                   Set Experiment Run Parameters\n#######################################################################\n\nset       NX  = `grep '^\\s*NX:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset       NY  = `grep '^\\s*NY:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_IM  = `grep '^\\s*AGCM_IM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_JM  = `grep '^\\s*AGCM_JM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_LM  = `grep '^\\s*AGCM_LM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_IM  = `grep '^\\s*OGCM\\.IM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_JM  = `grep '^\\s*OGCM\\.JM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n{{ COUPLED }} set  OGCM_LM  = `grep '^\\s*OGCM\\.LM:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NX  = `grep '^\\s*OGCM\\.NX:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NY  = `grep '^\\s*OGCM\\.NY:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n\n# Calculate number of cores/nodes for IOSERVER\n# --------------------------------------------\n\nset USE_IOSERVER      = {{ USE_IOSERVER }}\nset NUM_OSERVER_NODES = `grep '^\\s*IOSERVER_NODES:'  $HOMDIR/AGCM.rc | cut -d: -f2`\nset NUM_BACKEND_PES   = `grep '^\\s*NUM_BACKEND_PES:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.2712\nContent: # Coupled Ocean Resolution\n    # ------------------------\n    CORSLV:\n    if( \"$OCNMODEL\" == \"MIT\" ) then\n        if ( $AGCM_IM != \"c90\" ) then\n            echo \"You MUST select c90 atmospheric resolution for MIT ocean!\"\n            exit 1\n        endif\n        set OGRIDTYP = \"MITLLC\"\n        set OGCM_JM = 15\n        set OGCM_IM = `expr $OGCM_JM \\* 360`\n\n    else if ( $OCEAN_NAME == \"MOM\" ) then\n        set Resolution = `echo 360 200`\n        echo \"Enter the Ocean Lat/Lon ${C1}Horizontal Resolution${CN}: ${C2}IM JM${CN} (Default:\" $Resolution\")\"\n        set Resolution = `echo $<`\n        set num = $#Resolution\n        if( $num == 2 ) then\n           set OGCM_IM = $Resolution[1]\n           set OGCM_JM = $Resolution[2]\n        else\n           set Resolution = `echo 360 200`\n\n           if( $num == 0 ) then\n              set OGCM_IM = $Resolution[1]\n              set OGCM_JM = $Resolution[2]\n           else\n              goto CORSLV\n           endif\n        endif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file5 (gcm_setup.txt)\nRelevance: 0.2605\nContent: if( $HRCODE != 'o1' & \\\n        $HRCODE != 'o2' & \\\n        $HRCODE != 'o3' & \\\n        $HRCODE != 'cs' ) goto DORSLV\n    if( $HRCODE == 'o1' ) then\n        set Resolution = `echo  360  180`\n        set OGCM_IM  = $Resolution[1]\n        set OGCM_JM  = $Resolution[2]\n        set OGCM_GRID_TYPE = LatLon\n        set OGCM_NF = 1\n        set OCEAN_TAG = Reynolds\n        set SSTNAME  = SST\n        set OCEANOUT = \"360x180\"\n        set SSTFILE  = dataoceanfile_MERRA_sst_1971-current.${OGCM_IM}x${OGCM_JM}.LE\n        set ICEFILE  = dataoceanfile_MERRA_fraci_1971-current.${OGCM_IM}x${OGCM_JM}.LE\n        set KPARFILE = SEAWIFS_KPAR_mon_clim.${OGCM_IM}x${OGCM_JM}\n        set OGRIDTYP = \"DE\"\n        set LATLON_OGCM = \"\"\n        set CUBE_OGCM = \"#DELETE\"\n        set OSTIA    = \"#DELETE\"\n        set DATAOCEAN = \"\"\n    endif\n    if( $HRCODE == 'o2' ) then\n        set Resolution = `echo 1440 720`\n        set OGCM_IM  = $Resolution[1]\n        set OGCM_JM  = $Resolution[2]\n        set OGCM_GRID_TYPE = LatLon\n        set OGCM_NF = 1\n        set OCEAN_TAG = MERRA-2\n        set SSTNAME  = MERRA2\n        set OCEANOUT = \"1440x720\"\n        set SSTFILE  = dataoceanfile_MERRA2_SST.${OGCM_IM}x${OGCM_JM}.\\${YEAR}.data\n        set ICEFILE  = dataoceanfile_MERRA2_ICE.${OGCM_IM}x${OGCM_JM}.\\${YEAR}.data\n        set KPARFILE = SEAWIFS_KPAR_mon_clim.${OGCM_IM}x${OGCM_JM}\n        set OGRIDTYP = \"DE\"\n        set LATLON_OGCM = \"\"\n        set CUBE_OGCM = \"#DELETE\"\n        set OSTIA    = \"\"\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.1936\nContent: if( $nymdc < ${AMIP_Transition_Date} ) then\n            set AMIP_EMISSIONS_DIRECTORY = $EXPDIR/RC/AMIP.20C\n            if( $nymdf > ${AMIP_Transition_Date} ) then\n             set nymdf = ${AMIP_Transition_Date}\n             set oldstring = `grep '^\\s*END_DATE:' CAP.rc`\n             set newstring = \"END_DATE: $nymdf $nhmsf\"\n             /bin/mv CAP.rc CAP.tmp\n                        cat CAP.tmp | sed -e \"s?$oldstring?$newstring?g\" > CAP.rc\n            endif\n       else\n            set AMIP_EMISSIONS_DIRECTORY = $EXPDIR/RC/AMIP\n       endif\n    else\n       set AMIP_EMISSIONS_DIRECTORY = $EXPDIR/RC/AMIP\n    endif\n\n    if( $AGCM_LM == 72 ) then\n        cp ${AMIP_EMISSIONS_DIRECTORY}/*.rc .\n        cp ${AMIP_EMISSIONS_DIRECTORY}/*.yaml .\n    else\n        set files = `/bin/ls -1 ${AMIP_EMISSIONS_DIRECTORY}/*.rc ${AMIP_EMISSIONS_DIRECTORY}/*.yaml`\n        foreach file ($files)\n          /bin/rm -f `basename $file`\n          /bin/rm -f dummy\n          cp $file dummy\n          cat dummy | sed -e \"s|/L72/|/L${AGCM_LM}/|g\" | sed -e \"s|z72|z${AGCM_LM}|g\" > `basename $file`\n        end\n    endif\n\nendif\n\n# Set WW3 start date and time\n# ---------------------------\nif( $wavewatch ) then\n    cp ww3_multi.nml ww3_multi.nml.orig\n    awk '{$1=$1};1' < ww3_multi.nml.orig > ww3_multi.nml\n\n    # set start date\n    set oldstring =  `grep '^\\s*DOMAIN%START' ww3_multi.nml`\n    set newstring =  \"DOMAIN%START = '${nymdc} ${nhmsc}'\"\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.1920\nContent: {{ SINGULARITY_BUILD }} setenv SINGULARITY_SANDBOX {{ SINGULARITY_SANDBOX }}\n{{ SINGULARITY_BUILD }}\n{{ SINGULARITY_BUILD }} # Error out if SINGULARITY_SANDBOX is not set\n{{ SINGULARITY_BUILD }} if( $SINGULARITY_SANDBOX == \"\" ) then\n{{ SINGULARITY_BUILD }}    echo \"ERROR: You must set SINGULARITY_SANDBOX to the path to your Singularity sandbox\"\n{{ SINGULARITY_BUILD }}    exit 1\n{{ SINGULARITY_BUILD }} endif\n{{ SINGULARITY_BUILD }}\n{{ SINGULARITY_BUILD }} # If SINGULARITY_SANDBOX is non-empty, then run executable in singularity sandbox\n{{ SINGULARITY_BUILD }} echo \"We are running under Singularity\"\n{{ SINGULARITY_BUILD }} echo \"\"\n{{ SINGULARITY_BUILD }}\n{{ SINGULARITY_BUILD }} # Load the Singularity module\n{{ SINGULARITY_BUILD }} module load singularity\n{{ SINGULARITY_BUILD }}\n{{ SINGULARITY_BUILD }} # Set Singularity Bind Paths. Note: These are dependent on where you are running.\n{{ SINGULARITY_BUILD }} # By default, we'll assume you are running this script from NOBACKUP\n{{ SINGULARITY_BUILD }}\n{{ SINGULARITY_BUILD }} setenv REAL_BIND_PATH {{ REAL_BIND_PATH }}\n{{ SINGULARITY_BUILD }} setenv BASE_BIND_PATH {{ BASE_BIND_PATH }}\n{{ SINGULARITY_BUILD }} setenv BOUNDARY_DIR {{ BOUNDARY_DIR }}\n{{ SINGULARITY_BUILD }} setenv SINGULARITY_BIND_PATH \"-B ${NOBACKUP}:${NOBACKUP}:rw,${REAL_BIND_PATH}:${REAL_BIND_PATH}:rw,${BASE_BIND_PATH}:${BASE_BIND_PATH}:ro,${BOUNDARY_DIR}:${BOUNDARY_DIR}:ro\"\n{{ SINGULARITY_BUILD }}\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.1899\nContent: {{ GCMRUN_CATCHCN }}set LSM_CHOICE = `grep LSM_CHOICE:  AGCM.rc | cut -d':' -f2`\n{{ GCMRUN_CATCHCN }}if ($LSM_CHOICE == 2) then\n{{ GCMRUN_CATCHCN }}  grep -v \"'CNFROOTC'\" HISTORY.rc > Hist_tmp.rc && mv Hist_tmp.rc HISTORY.rc\n{{ GCMRUN_CATCHCN }}endif\n#######################################################################\n#                  Setup executable\n#######################################################################\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.1877\nContent: #!/bin/csh -f\n\n#######################################################################\n#                     Batch Parameters for Run Job\n#######################################################################\n\n#{{ BATCH_TIME }}{{ RUN_T }}\n#{{ RUN_P }}\n#{{ BATCH_JOBNAME }}{{ RUN_N }}\n#{{ RUN_Q }}\n#{{ BATCH_GROUP }}\n#{{ BATCH_JOINOUTERR }}\n#@BATCH_NAME -o gcm_run.o@RSTDATE\n\n#######################################################################\n#                         System Settings\n#######################################################################\n\numask 022\n\nlimit stacksize unlimited\n\n#######################################################################\n#           Architecture Specific Environment Variables\n#######################################################################\n\nsetenv ARCH `uname`\n\nsetenv SITE             {{ SITE }}\nsetenv GEOSDIR          {{ GEOSDIR }}\nsetenv GEOSBIN          {{ GEOSBIN }}\nsetenv GEOSETC          {{ GEOSETC }}\nsetenv GEOSUTIL         {{ GEOSSRC }}\n\nsource $GEOSBIN/g5_modules\nsetenv {{ LD_LIBRARY_PATH_CMD }} \"${LD_LIBRARY_PATH}:${GEOSDIR}/lib\"\n# We only add BASEDIR to the {{ LD_LIBRARY_PATH_CMD }} if BASEDIR is defined (i.e., not running with Spack)\nif ( $?BASEDIR ) then\n    setenv {{ LD_LIBRARY_PATH_CMD }} \"${{'{'}}{{LD_LIBRARY_PATH_CMD}}{{'}'}}:${BASEDIR}/${ARCH}/lib\"\n    setenv PATH \"${PATH}:${BASEDIR}/${ARCH}/bin\"\nendif\n\nsetenv RUN_CMD \"{{ RUN_CMD }}\"\n\nsetenv GCMVER `cat $GEOSETC/.AGCM_VERSION`\necho   VERSION: $GCMVER\n"}}


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_l9tKZtg7SOGuHE9fms6oDg","name":"file_search","args":"{\"query\":\"gcm_post gcm_archive gcm_plot separate jobs scripts\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.4941\nContent: # Change OLDEXPID to NEWEXPID in __init__.py if it exists\n# -------------------------------------------------------\nif ( -e $NEWHOMDIR/__init__.py ) then\n   sed -i -e \"/$OLDEXPID/ s#$OLDEXPID#$NEWEXPID#\" $NEWHOMDIR/__init__.py\nendif\n\n# -------------------------\n# Construct the new job ids\n# -------------------------\n\n    set RUN_N=`echo $NEWEXPID | cut -b1-200`_RUN\n   set RUN_FN=`echo $NEWEXPID | cut -b1-200`_FCST\n   set POST_N=`echo $NEWEXPID | cut -b1-199`_POST\n   set PLOT_N=`echo $NEWEXPID | cut -b1-200`_PLT\n   set MOVE_N=`echo $NEWEXPID | cut -b1-200`_MOVE\nset ARCHIVE_N=`echo $NEWEXPID | cut -b1-199`_ARCH\nset REGRESS_N=`echo $NEWEXPID | cut -b1-199`_RGRS\n\nsed -i -e \"/^#PBS -N/ s#\\(PBS -N \\)\\(.*\\)#\\1$RUN_N#\"     \\\n       -e \"/^#SBATCH --job-name=/ s#\\(SBATCH --job-name=\\)\\(.*\\)#\\1$RUN_N#\"     $NEWHOMDIR/gcm_run.j\nsed -i -e \"/^#PBS -N/ s#\\(PBS -N \\)\\(.*\\)#\\1$RUN_FN#\"    \\\n       -e \"/^#SBATCH --job-name=/ s#\\(SBATCH --job-name=\\)\\(.*\\)#\\1$RUN_FN#\"    $NEWEXPDIR/forecasts/gcm_forecast.tmpl\nsed -i -e \"/^#PBS -N/ s#\\(PBS -N \\)\\(.*\\)#\\1$POST_N#\"    \\\n       -e \"/^#SBATCH --job-name=/ s#\\(SBATCH --job-name=\\)\\(.*\\)#\\1$POST_N#\" \\\n       -e \"/^setenv BATCHNAME/ s#\\(setenv BATCHNAME *\\)\\(.*\\)#\\1 $POST_N#\"      $NEWEXPDIR/post/gcm_post.j\nsed -i -e \"/^#PBS -N/ s#\\(PBS -N \\)\\(.*\\)#\\1$PLOT_N#\"    \\\n       -e \"/^#SBATCH --job-name=/ s#\\(SBATCH --job-name=\\)\\(.*\\)#\\1$PLOT_N#\"    $NEWEXPDIR/plot/gcm_plot.tmpl\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file1 (gcm_run.txt)\nRelevance: 0.4667\nContent: #!/bin/csh -f\n\n#######################################################################\n#                     Batch Parameters for Run Job\n#######################################################################\n\n#{{ BATCH_TIME }}{{ RUN_T }}\n#{{ RUN_P }}\n#{{ BATCH_JOBNAME }}{{ RUN_N }}\n#{{ RUN_Q }}\n#{{ BATCH_GROUP }}\n#{{ BATCH_JOINOUTERR }}\n#@BATCH_NAME -o gcm_run.o@RSTDATE\n\n#######################################################################\n#                         System Settings\n#######################################################################\n\numask 022\n\nlimit stacksize unlimited\n\n#######################################################################\n#           Architecture Specific Environment Variables\n#######################################################################\n\nsetenv ARCH `uname`\n\nsetenv SITE             {{ SITE }}\nsetenv GEOSDIR          {{ GEOSDIR }}\nsetenv GEOSBIN          {{ GEOSBIN }}\nsetenv GEOSETC          {{ GEOSETC }}\nsetenv GEOSUTIL         {{ GEOSSRC }}\n\nsource $GEOSBIN/g5_modules\nsetenv {{ LD_LIBRARY_PATH_CMD }} \"${LD_LIBRARY_PATH}:${GEOSDIR}/lib\"\n# We only add BASEDIR to the {{ LD_LIBRARY_PATH_CMD }} if BASEDIR is defined (i.e., not running with Spack)\nif ( $?BASEDIR ) then\n    setenv {{ LD_LIBRARY_PATH_CMD }} \"${{'{'}}{{LD_LIBRARY_PATH_CMD}}{{'}'}}:${BASEDIR}/${ARCH}/lib\"\n    setenv PATH \"${PATH}:${BASEDIR}/${ARCH}/bin\"\nendif\n\nsetenv RUN_CMD \"{{ RUN_CMD }}\"\n\nsetenv GCMVER `cat $GEOSETC/.AGCM_VERSION`\necho   VERSION: $GCMVER\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.4333\nContent: if( $OGCM == TRUE ) if(! -e $EXPDIR/RESTART ) mkdir -p $EXPDIR/RESTART\n\n\n# Rename and Move Files to Relevant Experiment Work Sub-Directories\n# -----------------------------------------------------------------\n/bin/mv $HOMDIR/gcm_post.j          $EXPDIR/post\n/bin/mv $HOMDIR/gcm_plot.tmpl       $EXPDIR/plot\n/bin/mv $HOMDIR/gcm_quickplot.csh   $EXPDIR/plot\n/bin/mv $HOMDIR/gcm_moveplot.j      $EXPDIR/plot\n/bin/mv $HOMDIR/gcm_archive.j       $EXPDIR/archive\n/bin/mv $HOMDIR/gcm_regress.j       $EXPDIR/regress\n/bin/mv $HOMDIR/gcm_forecast.tmpl   $EXPDIR/forecasts\n/bin/mv $HOMDIR/gcm_forecast.setup  $EXPDIR/forecasts\n/bin/cp $GEOSUTIL/post/plot.rc      $EXPDIR/plot\n/bin/cp $GEOSUTIL/post/post.rc      $EXPDIR/post\n/bin/mv $HOMDIR/linkbcs.tmpl        $EXPDIR/linkbcs\n\n/bin/mv $HOMDIR/CAP.rc.tmpl         $HOMDIR/CAP.rc\n/bin/mv $HOMDIR/AGCM.rc.tmpl        $HOMDIR/AGCM.rc\n/bin/mv $HOMDIR/HISTORY.rc.tmpl     $HOMDIR/HISTORY.rc\n\nif( $OGCM == TRUE  & \"$OCNMODEL\" != \"MIT\" ) /bin/mv $HOMDIR/plotocn.j       $EXPDIR/plot\n\n#######################################################################\n#       Modify RC Directory for LM and GOCART.data/GOCART Options\n#######################################################################\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file3 (gcm_run.txt)\nRelevance: 0.4209\nContent: if( $GCMEMIP == TRUE ) then\n     foreach rst ( `/bin/ls -1 *_rst` )\n        /bin/rm -f $EXPDIR/restarts/$RSTDATE/$rst\n     end\n        /bin/rm -f $EXPDIR/restarts/$RSTDATE/cap_restart\n     foreach rst ( `/bin/ls -1 *_rst` )\n       cp $rst $EXPDIR/restarts/$RSTDATE/$rst &\n     end\n     wait\n     cp cap_restart $EXPDIR/restarts/$RSTDATE/cap_restart\nelse\n     foreach rst ( `/bin/ls -1 *_rst` )\n        /bin/rm -f $EXPDIR/$rst\n     end\n        /bin/rm -f $EXPDIR/cap_restart\n     foreach rst ( `/bin/ls -1 *_rst` )\n       cp $rst $EXPDIR/$rst &\n     end\n     wait\n     cp cap_restart $EXPDIR/cap_restart\n\n     if( $wavewatch ) then\n        set rst_ww3 = \"restart.ww3\"\n        /bin/rm -f $EXPDIR/$rst_ww3\n        cp $rst_ww3 $EXPDIR/$rst_ww3 &\n        wait\n     endif\nendif\n\n{{ COUPLED }} cp -rf RESTART $EXPDIR\n\nif ( $rc == 0 ) then\n      cd  $HOMDIR\n      if ( $GCMEMIP == TRUE ) then\n          if( $capdate < $enddate ) {{ BATCH_CMD }} $HOMDIR/gcm_run.j$RSTDATE\n          else\n          if( $capdate < $enddate ) {{ BATCH_CMD }} $HOMDIR/gcm_run.j\n      endif\nendif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.4170\nContent: # ------------------------------------------------------\n# To setup the clone, we need to look in a couple files,\n# so make sure they are readable\n# ------------------------------------------------------\n\nif ( ! -r $CLONEDIR/gcm_run.j ) then\n   echo\n   echo \"$CLONEDIR/gcm_run.j is not readable. Please check permissions.\"\n   exit 1\nendif\n\nif ( ! -r $CLONEDIR/HISTORY.rc ) then\n   echo\n   echo \"$CLONEDIR/HISTORY.rc is not readable. Please check permissions.\"\n   exit 1\nendif\n\n# -----------------------------------------\n# Grab the old EXPID, and other information\n# -----------------------------------------\n\nset  OLDEXPID=`awk '/^EXPID/ {print $2}' $CLONEDIR/HISTORY.rc`\nset OLDHOMDIR=`awk '/^setenv +HOMDIR/ {print $3}' $CLONEDIR/gcm_run.j`\nset OLDEXPDIR=`awk '/^setenv +EXPDIR/ {print $3}' $CLONEDIR/gcm_run.j`\nset   OLDUSER=`/bin/ls -l $CLONEDIR/gcm_run.j | awk '{print $3}'`\n\nsetenv ARCH      `uname`\nsetenv GEOSDIR  /`grep \"setenv GEOSDIR\" $CLONEDIR/gcm_run.j | cut -d'/' -f2-`\nsetenv GEOSSRC  ${GEOSDIR}\nsetenv GEOSBIN  ${GEOSDIR}/bin\nsetenv GEOSETC  ${GEOSDIR}/etc\nsetenv GEOSUTIL ${GEOSDIR}\nsetenv GCMVER   `cat ${GEOSETC}/.AGCM_VERSION`\n\n# -------------------------------------------------\n# Figure out how this person usually runs the model\n# -------------------------------------------------\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file5 (gcm_run.txt)\nRelevance: 0.4144\nContent: if ($rc == 0) then\n\n$GEOSUTIL/post/gcmpost.script -source $EXPDIR -movefiles\n\nif( $FSEGMENT != 00000000 ) then\n     set REPLAY_BEG_DATE = `grep '^\\s*BEG_REPDATE:' $HOMDIR/CAP.rc | cut -d: -f2`\n     set REPLAY_END_DATE = `grep '^\\s*END_REPDATE:' $HOMDIR/CAP.rc | cut -d: -f2`\n     set nday            = `echo $FSEGMENT | bc`\n         @ dt  = 10800 - 86400 * $nday\n     set date  = `$GEOSBIN/tick $nymdc $nhmsc $dt`\n     set nymdz =  $date[1]\n     set nhmsz =  $date[2]\n\n     if( $nymdz >= ${REPLAY_BEG_DATE} & \\\n         $nymdz <= ${REPLAY_END_DATE} ) then\n         setenv CYCLED .TRUE.\n         $EXPDIR/forecasts/gcm_forecast.setup $nymdz $nymdz $nday TRUE\n     endif\nendif\n\nendif\n\n#######################################################################\n#                         Update Iteration Counter\n#####