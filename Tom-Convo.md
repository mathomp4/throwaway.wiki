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


**User**
please proceed.


**ChatGSFC**
I'll analyze the two files you've attached. Let me examine them to extract the key patterns and map them to our modern architecture.


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_t18P4gQsT1anLA5ad84z4Q","name":"file_search","args":"{\"query\":\"experiment setup parameters EXPID EXPDSC configuration\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.3949\nContent: #######################################################################\n#                        Determine site\n#######################################################################\n\nif ($SINGULARITY_RUN_SITE == \"\") then\n   setenv SITE `awk '{print $2}' $ETCDIR/SITE.rc`\nelse\n   setenv SITE $SINGULARITY_RUN_SITE\nendif\n\n#######################################################################\n#                 Test for Compiler and MPI Setup\n#######################################################################\n\n# Get MPI stack from CMake\nset MPI_STACK = @MPI_STACK@\n\n#######################################################################\n#               Enter Experiment Specific Run Parameters\n#######################################################################\n\necho\necho \"Enter the ${C1}Experiment ID${CN}:\"\nset EXPID = $<\n\nDESC:\necho \"Enter a 1-line ${C1}Experiment Description${CN}:\"\nset EXPTMP =  `echo $<`\nif( $#EXPTMP == 0 ) goto DESC\nset EXPDSC =  $EXPTMP[1]\nforeach WORD ($EXPTMP)\nif( $WORD !=  $EXPDSC ) set EXPDSC = `echo ${EXPDSC}_${WORD}`\nend\n\nGEOSTAG:\nset GEOSTAG = `cat ${ETCDIR}/.AGCM_VERSION`\n\n#######################################################################\n#            Test to see if you want to CLONE old experiment\n#######################################################################\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.3907\nContent: # EXP Directory (for Output Data and Restarts)\n# --------------------------------------------\n    set check =  FALSE\nwhile( $check == FALSE )\n  if( -e $HOME/.EXPDIRroot ) then\n         set EXPDIRroot = `cat $HOME/.EXPDIRroot`\n  else\n         set EXPDIRroot = $WRKDIR\n  endif\n  setenv EXPDIR_def $EXPDIRroot/$EXPID\n  echo \"\"\n  echo \"Enter Desired Location for the ${C1}EXPERIMENT${CN} Directory (to contain model output and restart files)\"\n  echo \"Hit ENTER to use Default Location:\"\n  echo \"----------------------------------\"\n  echo \"Default:  ${C2}${EXPDIR_def}${CN}\"\n  set   NUEXPDIR  = $<\n  if( .$NUEXPDIR != . ) then\n       setenv EXPDIR     $NUEXPDIR\n       setenv EXPDIR_def $NUEXPDIR\n  else\n       setenv EXPDIR  $EXPDIR_def\n  endif\n\n  if( \"$EXPID\" != `basename $EXPDIR` ) then\n       echo \"\\!\\! The ${C1}EXPERIMENT${CN} Directory MUST point to the ${C1}EXPID${CN}: ${C2}${EXPID}${CN}\"\n       echo \" \"\n  else\n      set check = TRUE\n  endif\nend\nmkdir -p $EXPDIR\n\n\n\n# Build HOME Root Directory\n# -------------------------\n@ n = 1\nset root = `echo $HOMDIR | cut -d / -f$n`\nwhile( .$root == . )\n@ n = $n + 1\nset root = `echo $HOMDIR | cut -d / -f$n`\nend\n\nset HOMDIRroot = ''\nwhile( $root != $EXPID )\nset HOMDIRroot = `echo ${HOMDIRroot}/${root}`\n@ n = $n + 1\nset root = `echo $HOMDIR | cut -d / -f$n`\nend\nif( -e $HOME/.HOMDIRroot ) /bin/rm $HOME/.HOMDIRroot\necho $HOMDIRroot > $HOME/.HOMDIRroot\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.3769\nContent: # Set Default Readers and Writers\n# -------------------------------\n     set NUM_READERS = 1\n     set NUM_WRITERS = 1\n\n# Set default CONVPAR_OPTION to GF\n# (set to NONE at C2880 and C5760)\n# --------------------------------\n     set CONVPAR_OPTION = GF\n\n# Default Run Parameters\n# ----------------------\nsource $BINDIR/set_resolution_params.csh $AGCM_IM $CLDMICRO $OGCM $OCNMODEL\n\nset OGCM_IS_FCST = 0\nset FVCUBED         = \"\"\nset AGCM_GRIDNAME   = \"PE${AGCM_IM}x${AGCM_JM}-CF\"\nif( ${OGRIDTYP} == 'CF' ) then\n   set OGCM_GRIDNAME   = \"OC${OGCM_IM}x${OGCM_JM}-${OGRIDTYP}\"\nelse\n    if( \"$OCNMODEL\" == \"MIT\" ) then\n        set OGCM_GRIDNAME   = \"${OGRIDTYP}${OGCM_IM}x${OGCM_JM}-${OGRIDTYP}\"\n    else\n        set OGCM_GRIDNAME   = \"PE${OGCM_IM}x${OGCM_JM}-${OGRIDTYP}\"\n    endif\nendif\nset BCSRES          = \"${ATMOS_RES}_${OCEAN_RES}\"\nset RES_DATELINE    = '${AGCM_IM}x${AGCM_JM}'\nset TILEDATA        = \"${ATMOS_RES}_${OCEAN_RES}_Pfafstetter.til\"\nset TILEBIN         = \"${ATMOS_RES}_${OCEAN_RES}_Pfafstetter.TIL\"\nif( $HIST_IM >= $OGCM_IM ) then\n   set INTERPOLATE_SST = 1\nelse\n   set INTERPOLATE_SST = 0\nendif\n\nset BEG_DATE =  '18910301 000000'\nset END_DATE =  '29990302 210000'\nset JOB_SGMT = \"$JOB_SGMT 000000\"\n\n#######################################################################\n#           Setting for Microphysics                                  #\n#######################################################################\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file3 (gcm_run.txt)\nRelevance: 0.3698\nContent: endif # is TSE_TMPDIR defined\n\ncd $SCRDIR\n\n#######################################################################\n#                   Set Experiment Run Parameters\n#######################################################################\n\nset       NX  = `grep '^\\s*NX:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset       NY  = `grep '^\\s*NY:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_IM  = `grep '^\\s*AGCM_IM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_JM  = `grep '^\\s*AGCM_JM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_LM  = `grep '^\\s*AGCM_LM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_IM  = `grep '^\\s*OGCM\\.IM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_JM  = `grep '^\\s*OGCM\\.JM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n{{ COUPLED }} set  OGCM_LM  = `grep '^\\s*OGCM\\.LM:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NX  = `grep '^\\s*OGCM\\.NX:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NY  = `grep '^\\s*OGCM\\.NY:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n\n# Calculate number of cores/nodes for IOSERVER\n# --------------------------------------------\n\nset USE_IOSERVER      = {{ USE_IOSERVER }}\nset NUM_OSERVER_NODES = `grep '^\\s*IOSERVER_NODES:'  $HOMDIR/AGCM.rc | cut -d: -f2`\nset NUM_BACKEND_PES   = `grep '^\\s*NUM_BACKEND_PES:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.3626\nContent: setenv BOUNDARY_DIR /discover/nobackup/projects/gmao\n              setenv BC_BASE ${BOUNDARY_DIR}/bcs_shared/fvInput/ExtData/esm/tiles\n              setenv BCSDIR  ${BC_BASE}/${LSM_BCS}                                            # location of Boundary Conditions\n              setenv REPLAY_ANA_EXPID x0039                                                   # Default Analysis Experiment for REPLAY\n              setenv REPLAY_ANA_LOCATION ${BOUNDARY_DIR}/g6dev/ltakacs/x0039                  # Default Analysis Location   for REPLAY\n              setenv M2_REPLAY_ANA_LOCATION ${BOUNDARY_DIR}/merra2/data                       # Default Analysis Location   for M2 REPLAY\n\n              setenv BCS_INPUT_BASE ${BOUNDARY_DIR}/bcs_shared/make_bcs_inputs/atmosphere     # Base of the new topography layout\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file5 (gcm_setup.txt)\nRelevance: 0.3248\nContent: s/{{ INTERPOLATE_SST }}/$INTERPOLATE_SST/g\ns/{{ HIST_IM }}/$HIST_IM/g\ns/{{ HIST_JM }}/$HIST_JM/g\ns/{{ CLIM_IM }}/$CLIM_IM/g\ns/{{ CLIM_JM }}/$CLIM_JM/g\n\ns/{{ ISCCP_SATSIM }}/1/g\ns/{{ MODIS_SATSIM }}/0/g\ns/{{ RADAR_SATSIM }}/0/g\ns/{{ LIDAR_SATSIM }}/0/g\ns/{{ MISR_SATSIM }}/0/g\ns/{{ SATSIM }}/0/g\n\ns/{{ USE_SKIN_LAYER }}/1/g\ns/{{ ANALYZE_TS }}/0/g\n\ns/{{ LSM_CHOICE }}/$LSM_CHOICE/g\n\ns/{{ MP_TURN_OFF_WSUB_EXTDATA }}/$MP_TURN_OFF_WSUB_EXTDATA/g\n\ns?{{ BACM_1M_ }}?$BACM_1M_?g\ns?{{ GFDL_1M_ }}?$GFDL_1M_?g\ns?{{ MGB2_2M_ }}?$MGB2_2M_?g\n\ns?{{ PRELOAD_COMMAND }}?$PRELOAD_COMMAND?g\ns?{{ LD_LIBRARY_PATH_CMD }}?$LD_LIBRARY_PATH_CMD?g\ns?{{'{'}}{{LD_LIBRARY_PATH_CMD}}{{'}'}}?\\{$LD_LIBRARY_PATH_CMD\\}?g\ns?{{ RUN_CMD }}?$RUN_CMD?g\n\ns?{{ MODELATM }}?$MODELATM?g\ns?{{ USE_DATA_ATM4OCN }}?$USE_DATA_ATM4OCN?g\n\nEOF\n\n# Added FV3/GFDL-MP Specific Parameters\n# -------------------------------------\n\ncat >> $HOMDIR/sedfile << EOF\n\ns?{{ FV_SCHMIDT }}?$SCHMIDT?g\ns?{{ FV_STRETCH_FAC }}?$STRETCH_FAC?g\ns?{{ FV_TARGET_LON }}?$TARGET_LON?g\ns?{{ FV_TARGET_LAT }}?$TARGET_LAT?g\n\nEOF\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.3183\nContent: setenv RUN_CMD \"{{ RUN_CMD }}\"\n\nsetenv GCMVER `cat $GEOSETC/.AGCM_VERSION`\necho   VERSION: $GCMVER\n\n#######################################################################\n#             Experiment Specific Environment Variables\n#######################################################################\n\n\nsetenv  EXPID   {{ EXPID }}\nsetenv  EXPDIR  {{ EXPDIR }}\nsetenv  HOMDIR  {{ HOMDIR }}\n\nsetenv  RSTDATE @RSTDATE\nsetenv  GCMEMIP @GCMEMIP\n\n#######################################################################\n#                 Create Experiment Sub-Directories\n#######################################################################\n\nif (! -e $EXPDIR/restarts   ) mkdir -p $EXPDIR/restarts\nif (! -e $EXPDIR/holding    ) mkdir -p $EXPDIR/holding\nif (! -e $EXPDIR/archive    ) mkdir -p $EXPDIR/archive\nif (! -e $EXPDIR/post       ) mkdir -p $EXPDIR/post\nif (! -e $EXPDIR/plot       ) mkdir -p $EXPDIR/plot\n\nif( $GCMEMIP == TRUE ) then\n    if (! -e $EXPDIR/restarts/$RSTDATE ) mkdir -p $EXPDIR/restarts/$RSTDATE\n    set SCRDIR_NAME = scratch.$RSTDATE\nelse\n    set SCRDIR_NAME = scratch\nendif\n\n# Handling of TSE_TMPDIR\n# ----------------------\n#\n# TSE_TMPDIR only exists at NCCS so first we check if it is defined\n\nif ( $?TSE_TMPDIR ) then\n\n   # Next, we might not want to always use TSE_TMPDIR as the scratch\n   # if we need a permanent scratch directory for debugging or other\n   # purposes. So we can set a flag USE_TSE_TMPDIR to TRUE if we want\n   # and we default to TRUE\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.3173\nContent: {{ SINGULARITY_BUILD }} #######################################################################\n{{ SINGULARITY_BUILD }} #             Settings for Singularity - EXPERIMENTAL\n{{ SINGULARITY_BUILD }} #######################################################################\n{{ SINGULARITY_BUILD }}\n{{ SINGULARITY_BUILD }} # Based on work on discover, to run you need to load the same compiler\n{{ SINGULARITY_BUILD }} # and MPI to match those in the container. For example, if your container was\n{{ SINGULARITY_BUILD }} # built with:\n{{ SINGULARITY_BUILD }} #   GNU 11.2.0\n{{ SINGULARITY_BUILD }} #   Intel Fortran 2021.6.0 (aka Intel oneAPI 2022.1.0)\n{{ SINGULARITY_BUILD }} #   Intel MPI 2021.6.0 (aka Intel oneAPI 2022.1.0)\n{{ SINGULARITY_BUILD }} # then you would need to load:\n{{ SINGULARITY_BUILD }} #   source /usr/share/modules/init/csh\n{{ SINGULARITY_BUILD }} #   module purge\n{{ SINGULARITY_BUILD }} #   module load comp/gcc/11.2.0\n{{ SINGULARITY_BUILD }} #   module load comp/intel/2021.6.0\n{{ SINGULARITY_BUILD }} #   module load mpi/impi/2021.6.0\n{{ SINGULARITY_BUILD }} #\n{{ SINGULARITY_BUILD }} # And then also append ${GEOSDIR}/lib to LD_LIBRARY_PATH\n{{ SINGULARITY_BUILD }} #   setenv LD_LIBRARY_PATH ${LD_LIBRARY_PATH}:${GEOSDIR}/lib\n{{ SINGULARITY_BUILD }} #\n{{ SINGULARITY_BUILD }} # For now we use the fact that on discover we can source g5_modules\n{{ SINGULARITY_BUILD }} #\n{{ SINGULARITY_BUILD }} # If you are using singularity, set the path to the singularity sandbox here\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.2751\nContent: {{ MP_TURN_OFF_WSUB_EXTDATA }}# 1MOM and GFDL microphysics do not use WSUB_CLIM\n{{ MP_TURN_OFF_WSUB_EXTDATA }}# -------------------------------------------------\nif ($EXTDATA2G_TRUE == 0 ) then\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/mv WSUB_ExtData.rc WSUB_ExtData.tmp\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}cat WSUB_ExtData.tmp | sed -e '/^WSUB_CLIM/ s#ExtData.*#/dev/null#' > WSUB_ExtData.rc\nelse\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/mv WSUB_ExtData.yaml WSUB_ExtData.tmp\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}cat WSUB_ExtData.tmp | sed -e '/collection:/ s#WSUB_SWclim.*#/dev/null#' > WSUB_ExtData.yaml\nendif\n{{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/rm WSUB_ExtData.tmp\n\n# Generate the complete ExtData.rc\n# --------------------------------\nif(-e ExtData.rc )    /bin/rm -f   ExtData.rc\nset  extdata_files = `/bin/ls -1 *_ExtData.rc`\n\n# Switch to MODIS v6.1 data after Nov 2021\nif( $EXTDATA2G_TRUE == 0 ) then\n   set MODIS_Transition_Date = 20211101\n   if ( ${EMISSIONS} == OPS_EMISSIONS && ${MODIS_Transition_Date} <= $nymdc ) then\n       cat $extdata_files | sed 's|\\(qfed2.emis_.*\\).006.|\\1.061.|g' > ExtData.rc\n   else\n   cat $extdata_files > ExtData.rc\n   endif\nendif\n\nif( $EXTDATA2G_TRUE == 1 ) then\n\n  $GEOSBIN/construct_extdata_yaml_list.py GEOS_ChemGridComp.rc\n  touch ExtData.rc\n\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.2560\nContent: {{ GCMRUN_CATCHCN }}set LSM_CHOICE = `grep LSM_CHOICE:  AGCM.rc | cut -d':' -f2`\n{{ GCMRUN_CATCHCN }}if ($LSM_CHOICE == 2) then\n{{ GCMRUN_CATCHCN }}  grep -v \"'CNFROOTC'\" HISTORY.rc > Hist_tmp.rc && mv Hist_tmp.rc HISTORY.rc\n{{ GCMRUN_CATCHCN }}endif\n#######################################################################\n#                  Setup executable\n#######################################################################\n"}}


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_u8VxmLylSmS-8EPkyVJ0TA","name":"file_search","args":"{\"query\":\"ocean model OGCM coupled component selection MOM MIT DATA\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.5955\nContent: # Coupled Ocean Resolution\n    # ------------------------\n    CORSLV:\n    if( \"$OCNMODEL\" == \"MIT\" ) then\n        if ( $AGCM_IM != \"c90\" ) then\n            echo \"You MUST select c90 atmospheric resolution for MIT ocean!\"\n            exit 1\n        endif\n        set OGRIDTYP = \"MITLLC\"\n        set OGCM_JM = 15\n        set OGCM_IM = `expr $OGCM_JM \\* 360`\n\n    else if ( $OCEAN_NAME == \"MOM\" ) then\n        set Resolution = `echo 360 200`\n        echo \"Enter the Ocean Lat/Lon ${C1}Horizontal Resolution${CN}: ${C2}IM JM${CN} (Default:\" $Resolution\")\"\n        set Resolution = `echo $<`\n        set num = $#Resolution\n        if( $num == 2 ) then\n           set OGCM_IM = $Resolution[1]\n           set OGCM_JM = $Resolution[2]\n        else\n           set Resolution = `echo 360 200`\n\n           if( $num == 0 ) then\n              set OGCM_IM = $Resolution[1]\n              set OGCM_JM = $Resolution[2]\n           else\n              goto CORSLV\n           endif\n        endif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.5823\nContent: OGCM:\necho \"Do you wish to run the ${C1}COUPLED${CN} Ocean/Sea-Ice Model? (Default: ${C2}NO${CN} or ${C2}FALSE${CN})\"\nset   OGCM  = $<\nif( .$OGCM == . ) then\nset   OGCM  = FALSE\nelse\nset   OGCM  = `echo   $OGCM | tr \"[:lower:]\" \"[:upper:]\"`\nif(  $OGCM == \"Y\"     | \\\n     $OGCM == \"YES\"   | \\\n     $OGCM == \"T\"     | \\\n     $OGCM == \"TRUE\"  ) set OGCM = TRUE\nif(  $OGCM == \"N\"     | \\\n     $OGCM == \"NO\"    | \\\n     $OGCM == \"F\"     | \\\n     $OGCM == \"FALSE\" ) set OGCM = FALSE\n\nif( $OGCM != TRUE & $OGCM != FALSE ) then\necho\necho \"${C1}COUPLED${CN} must be set equal to TRUE or FALSE!\"\ngoto  OGCM\nelse\necho\nendif\nendif\n\nset MPT_SHEPHERD = \"\"\nif( $OGCM == TRUE ) then\n\n    set COUPLED   = \"\"\n    set DATAOCEAN = \"#DELETE\"\n    set OCEAN_NAME = \"\"\n    set OCEAN_PRELOAD = \"\"\n    set SEAICE_NAME = \"\"\n    set SEAICE_PRELOAD = \"\"\n\n    # Ocean Model\n    # -----------\n    OCNMODEL:\n    echo \"Choose an ${C1}Ocean Model${CN}: (Default: ${C2}MOM6${CN})\"\n    echo \"   ${C2}MOM5${CN}\"\n    echo \"   ${C2}MOM6${CN}\"\n    echo \"   ${C2}MIT${CN}\"\n\n    set OCNMODEL  = $<\n    if ( .$OCNMODEL == . ) then\n       set OCNMODEL  = \"MOM6\"\n    else\n       set OCNMODEL = `echo $OCNMODEL | tr \"[:lower:]\" \"[:upper:]\"`\n\n       if ( \"$OCNMODEL\" != \"MOM5\" & \"$OCNMODEL\" != \"MOM6\"  & \"$OCNMODEL\" != \"MIT\") then\n          echo\n          echo \"${C1}Ocean Model${CN} must be either MOM5, MOM6 or MIT!\"\n          goto OCNMODEL\n       else\n          echo\n       endif\n    endif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.5393\nContent: set mom5_warning=\"######################################################\\nYou (user) have chosen to set up a coupled model experiment with MOM5.\\nBe aware that such a set up is _known_ to have problems. See following for more details.\\nhttps://github.com/GEOS-ESM/MOM5/issues/19\\nIf your intent is to help _fix_ above issue, your help is much appreciated. Thank you and good luck!\\nOtherwise, until this above issue is _fixed_ you are on your own with above choice.\\n######################################################\"\n       echo \"\\033[31;5m\"${mom5_warning}\"\\033[0m\"\n       set MIT  = \"#DELETE\"\n    else if ( \"$OCNMODEL\" == \"MOM6\" ) then\n       set OCEAN_NAME=\"MOM6\"\n       set OGRIDTYP  = \"M6TP\"\n       set OCEAN_PRELOAD = 'env @PRELOAD_COMMAND=$GEOSDIR/lib/libmom6@CMAKE_SHARED_LIBRARY_SUFFIX@'\n       set MOM6=\"\"\n       set MOM5 = \"#DELETE\"\n       set DEFAULT_HISTORY_TEMPLATE=\"HISTORY.AOGCM.rc.tmpl\"\n       set MIT  = \"#DELETE\"\n    else if ( \"$OCNMODEL\" == \"MIT\" ) then\n       set OCEAN_NAME=\"MIT\"\n       set OGCM_GRID_TYPE = llc\n       set OGRIDTYP  = \"MITLLC\"\n       set MIT = \"\"\n       set DEFAULT_HISTORY_TEMPLATE=\"HISTORY.AOGCM_MITgcm.rc.tmpl\"\n       set MOM5 = \"#DELETE\"\n       set MOM6 = \"#DELETE\"\n    endif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.5242\nContent: else if ( \"$OCNMODEL\" == \"MOM6\" ) then\n       # For MOM6 we currently have only 3 allowed ocean resolutions based on the\n       # atmospheric resolution. The allowed are:\n       #\n       # Atm Res  Atm NXxNY  Atm IMxJM  Ocean NXxNY  Ocean IMxJM  Ocean LM\n       # -------  ---------  ---------  -----------  -----------  --------\n       # c12      1x6        12x72      3x2          72x36        50\n       # c90      5x36       90x540     90x2         540x458      50\n       # c180     30x36      180x1080   36x30        1440x1080    75\n       #\n       # See https://github.com/GEOS-ESM/GEOSgcm/wiki/Coupled-model-configurations-(GEOS-MOM6)\n\n       if ( $AGCM_IM == \"c12\" ) then\n          set OGCM_NX = 3\n          set OGCM_NY = 2\n          set OGCM_IM = 72\n          set OGCM_JM = 36\n          set OGCM_LM = 50\n       else if ( $AGCM_IM == \"c90\" ) then\n          set OGCM_NX = 90\n          set OGCM_NY = 2\n          set OGCM_IM = 540\n          set OGCM_JM = 458\n          set OGCM_LM = 50\n       else if ( $AGCM_IM == \"c180\" ) then\n          set OGCM_NX = 36\n          set OGCM_NY = 30\n          set OGCM_IM = 1440\n          set OGCM_JM = 1080\n          set OGCM_LM = 75\n       else\n          echo\n          echo \"ERROR: MOM6 is currently only supported for c12, c90, and c180 atmospheric resolutions\"\n          exit 1\n       endif\n    endif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.4845\nContent: EOF\n\nset FILES = \"gcm_run.j          \\\n             gcm_post.j         \\\n             gcm_archive.j      \\\n             gcm_regress.j      \\\n             gcm_plot.tmpl      \\\n             gcm_quickplot.csh  \\\n             gcm_moveplot.j     \\\n             gcm_forecast.tmpl  \\\n             gcm_forecast.setup \\\n             gcm_emip.setup     \\\n             CAP.rc.tmpl        \\\n             AGCM.rc.tmpl       \\\n             HISTORY.rc.tmpl    \\\n             logging.yaml       \\\n             linkbcs.tmpl       \"\nset FILES = `echo $FILES`\n\n# We need to make a temporary directory for these files as\n# other users might not be able to copy into the install/bin\n# directory where this is running\n\nset TMPOCEANDIR = `mktemp -d`\n\nif( $OGCM == TRUE & \"$OCNMODEL\" != \"MIT\" ) then\n   if ( $OCEAN_NAME == \"MOM\" ) then\n      /bin/cp ${ETCDIR}/MOM5/geos5/${OGCM_IM}x${OGCM_JM}/INPUT/input.nml ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM5/geos5/${OGCM_IM}x${OGCM_JM}/INPUT/*table ${TMPOCEANDIR}\n      set FILES = \"$FILES field_table \"\n   else if ( $OCEAN_NAME == \"MOM6\" ) then\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/MOM_input ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/MOM_override ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/input.nml ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/*table ${TMPOCEANDIR}\n      set FILES = \"$FILES MOM_input MOM_override data_table \"\n   endif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file5 (gcm_run.txt)\nRelevance: 0.4283\nContent: {{ MIT }} if (! -e mitocean_run) mkdir -p mitocean_run\n{{ MIT }} cd mitocean_run\n{{ MIT }}\n{{ MIT }} # link mit configuration and initialization files\n{{ MIT }} ln -sf $EXPDIR/mit_input/* .\n{{ MIT }} # link mitgcm restarts if exist\n{{ MIT }} /bin/ln -sf $EXPDIR/restarts/pic* .\n{{ MIT }} # make an archive folder for mitgcm run\n{{ MIT }} mkdir $EXPDIR/mit_output\n{{ MIT }}\n{{ MIT }} # Calculate segment time steps\n{{ MIT }} set mit_nTimeSteps = `cat ${SCRDIR}/AGCM.rc | grep OGCM_RUN_DT: | cut -d: -f2 | tr -s \" \" | cut -d\" \" -f2`\n{{ MIT }} @ mit_nTimeSteps = ${mitdt} / $mit_nTimeSteps\n{{ MIT }}\n{{ MIT }} #change namelist variables in data - nTimeSteps, chkptFreq and monitorFreq\n{{ MIT }} sed -i \"s/nTimeSteps.*/nTimeSteps       = ${mit_nTimeSteps},/\" data\n{{ MIT }} sed -i \"s/chkptFreq.*/chkptFreq        = ${mitdt}.0,/\" data\n{{ MIT }} sed -i \"s/pChkptFreq.*/pChkptFreq        = ${mitdt}.0,/\" data\n{{ MIT }} # get nIter0\n{{ MIT }}\n{{ MIT }} if (! -e ${EXPDIR}/restarts/MITgcm_restart_dates.txt ) then\n{{ MIT }}   set nIter0 = `grep nIter0 data | tr -s \" \" | cut -d\"=\" -f2 | cut -d\",\" -f1 | awk '{$1=$1;print}'`\n{{ MIT }} else\n{{ MIT }}   set nIter0 = `grep \"$nymdc $nhmsc\" ${EXPDIR}/restarts/MITgcm_restart_dates.txt | cut -d\" \" -f5`\n{{ MIT }}   if ( $nIter0 == \"\" ) then\n{{ MIT }}     echo \"No ocean restart file for $nymdc $nhmsc, exiting\"\n{{ MIT }}     echo \"If this is a new initialized experiment, delete:\"\n{{ MIT }}     echo \"${EXPDIR}/restarts/MITgcm_restart_dates.txt\"\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.4054\nContent: {{ COUPLED }} # MOM-Specific Output Files\n{{ COUPLED }} # -------------------------\n{{ MOM5 }} set dsets=\"ocean_month\"\n{{ MOM6 }} set dsets=\"ocean_state prog_z sfc_ave forcing\"\n{{ MOM5 }} foreach dset ( $dsets )\n{{ MOM5 }} set num = `/bin/ls -1 $dset.nc | wc -l`\n{{ MOM5 }} if($num != 0) then\n{{ MOM5 }}    if(! -e $EXPDIR/MOM_Output) mkdir -p $EXPDIR/MOM_Output\n{{ MOM5 }}    /bin/mv $SCRDIR/$dset.nc $EXPDIR/MOM_Output/$dset.${edate}.nc\n{{ MOM5 }} endif\n{{ MOM5 }} end\n{{ MOM6 }} foreach dset ( $dsets )\n{{ MOM6 }} set num = `/bin/ls -1 $dset.nc | wc -l`\n{{ MOM6 }} if($num != 0) then\n{{ MOM6 }}    if(! -e $EXPDIR/MOM_Output) mkdir -p $EXPDIR/MOM_Output\n{{ MOM6 }}    /bin/mv $SCRDIR/$dset.nc $EXPDIR/MOM_Output/$dset.${edate}.nc\n{{ MOM6 }} endif\n{{ MOM6 }} end\n\n{{ CICE6 }} # CICE6-Specific Output Files\n{{ CICE6 }} # -------------------------\n{{ CICE6 }} set dsets=\"iceh\"\n{{ CICE6 }} foreach dset ( $dsets )\n{{ CICE6 }}  set num = `/bin/ls -1 $dset.*.nc | wc -l`\n{{ CICE6 }}  if($num != 0) then\n{{ CICE6 }}     if(! -e $EXPDIR/CICE_Output) mkdir -p $EXPDIR/CICE_Output\n{{ CICE6 }}     /bin/mv $SCRDIR/$dset.*.nc $EXPDIR/CICE_Output/\n{{ CICE6 }}  endif\n{{ CICE6 }} end\n{{ CICE6 }}\n#######################################################################\n#                 Run Post-Processing and Forecasts\n#######################################################################\n\nif ($rc == 0) then\n\n$GEOSUTIL/post/gcmpost.script -source $EXPDIR -movefiles\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.3929\nContent: {{ MIT }} # ---------------------------------------------------\n{{ MIT }} # For MITgcm restarts - after running GEOSgcm.x\n{{ MIT }} # ---------------------------------------------------\n{{ MIT }}\n{{ MIT }} set STEADY_STATE_OCEAN=`grep STEADY_STATE_OCEAN AGCM.rc | cut -d':' -f2 | tr -d \" \"`\n{{ MIT }}\n{{ MIT }} # update ocean only if activated. Otherwize use the same pickups (passive ocean).\n{{ MIT }} if ( ${STEADY_STATE_OCEAN} != 0 ) then\n{{ MIT }}\n{{ MIT }}   if ( ${rc} == 0 ) then\n{{ MIT }}\n{{ MIT }}     # Update nIter0 for next segment\n{{ MIT }}     set znIter00 = `echo $nIter0 | awk '{printf(\"%010d\",$1)}'`\n{{ MIT }}     @ nIter0 = $nIter0 + $mit_nTimeSteps\n{{ MIT }}     set znIter0 = `echo $nIter0 | awk '{printf(\"%010d\",$1)}'`\n{{ MIT }}\n{{ MIT }}     # to update MITgcm restart list file\n{{ MIT }}     sed -i \"/${nIter0}/d\" ${EXPDIR}/restarts/MITgcm_restart_dates.txt\n{{ MIT }}     echo \"Date_GEOS5 $nymdf $nhmsf NITER0_MITgcm ${nIter0}\" >> ${EXPDIR}/restarts/MITgcm_restart_dates.txt\n{{ MIT }}\n{{ MIT }}     /bin/mv $SCRDIR/mitocean_run/STDOUT.0000 $EXPDIR/mit_output/STDOUT.${znIter00}\n{{ MIT }}\n{{ MIT }}   endif\n{{ MIT }}\n{{ MIT }}   cd $SCRDIR/mitocean_run\n{{ MIT }}\n{{ MIT }}   # Check existance of roling pickups\n{{ MIT }}   set nonomatch rp =  ( pickup*ckptA* )\n{{ MIT }}   echo $rp\n{{ MIT }}   # Rename and move them if exist\n{{ MIT }}   if ( -e $rp[1] ) then\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.3909\nContent: /bin/mv ww3_multi.nml ww3_multi.nml.tmp\n    cat ww3_multi.nml.tmp | sed -e \"s?$oldstring?$newstring?g\" > ww3_multi.nml\n    /bin/rm ww3_multi.nml.tmp\n\n    # set end date\n    set oldstring =  `grep '^\\s*DOMAIN%STOP' ww3_multi.nml`\n    set newstring =  \"DOMAIN%STOP = '${nymde} ${nhmse}'\"\n\n    /bin/mv ww3_multi.nml ww3_multi.nml.tmp\n    cat ww3_multi.nml.tmp | sed -e \"s?$oldstring?$newstring?g\" > ww3_multi.nml\n    /bin/rm ww3_multi.nml.tmp\nendif\n\n{{ COUPLED }}# gcm_setup will make sure AGCM.rc, MOM_override and CICE6 use a Ocean DT\n{{ COUPLED }}# consistent with CAP.rc HEARTBEAT_DT. But a user might change the\n{{ COUPLED }}# HEARTBEAT_DT in CAP.rc at run time, so we need to update the dt in\n{{ COUPLED }}# the other files\n\n{{ COUPLED }}set HEARTBEAT_DT = `grep '^\\s*HEARTBEAT_DT:' CAP.rc | cut -d: -f2 | awk '{print $1}'`\n\n{{ COUPLED }} sed -i -e \"s/OGCM_RUN_DT: [0-9]\\+\\(\\.[0-9]\\+\\)\\?/OGCM_RUN_DT: $HEARTBEAT_DT/g\" AGCM.rc\n{{ MOM5 }} sed -i -e \"s/dt_cpld = [0-9]\\+\\(\\.[0-9]\\+\\)\\?,/dt_cpld = $HEARTBEAT_DT,/g\" \\\n{{ MOM5 }}        -e \"s/dt_atmos = [0-9]\\+\\(\\.[0-9]\\+\\)\\?,/dt_atmos = $HEARTBEAT_DT,/g\" MOM_override\n{{ MOM6 }} sed -i -e \"s/DT = [0-9]\\+\\(\\.[0-9]\\+\\)\\?/DT = $HEARTBEAT_DT/g\" \\\n{{ MOM6 }}        -e \"s/DT_THERM = [0-9]\\+\\(\\.[0-9]\\+\\)\\?/DT_THERM = $HEARTBEAT_DT/g\" MOM_override\n{{ CICE6 }} sed -i -E \"s/^([[:space:]]*dt[[:space:]]*=[[:space:]]*)[0-9]+(\\.[0-9]+)?/\\1${HEARTBEAT_DT}/\" ice_in\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.3315\nContent: # Set OMP_NUM_THREADS\n# -------------------\nsetenv OMP_NUM_THREADS 1\nif ($OMP_NUM_THREADS > 1) then\n  setenv OMP_STACKSIZE 16M\n  setenv KMP_AFFINITY compact\n  echo OMP_STACKSIZE    $OMP_STACKSIZE\n  echo KMP_AFFINITY     $KMP_AFFINITY\n  ./strip GWD_GridComp.rc\n  sed -i -e \"s|FALSE|TRUE|g\" GWD_GridComp.rc\nendif\necho OMP_NUM_THREADS $OMP_NUM_THREADS\n\n# Run GEOSgcm.x\n# -------------\nif( $USE_SHMEM == 1 ) $GEOSBIN/RmShmKeys_sshmpi.csh >& /dev/null\n\nif( $USE_IOSERVER == 1 ) then\n   set IOSERVER_OPTIONS = \"--npes_model $MODEL_NPES --nodes_output_server $NUM_OSERVER_NODES\"\n   set IOSERVER_EXTRA   = \"--oserver_type multigroup --npes_backend_pernode $NUM_BACKEND_PES\"\nelse\n   set IOSERVER_OPTIONS = \"\"\n   set IOSERVER_EXTRA   = \"\"\nendif\n\n{{ SINGULARITY_BUILD }} {{ OCEAN_PRELOAD }} $RUN_CMD $TOTAL_PES $SINGULARITY_RUN $GEOSEXE $IOSERVER_OPTIONS $IOSERVER_EXTRA --logging_config 'logging.yaml'\n{{ NATIVE_BUILD }} {{ OCEAN_PRELOAD }} {{ SEVERAL_TRIES }} $RUN_CMD $TOTAL_PES $GEOSEXE $IOSERVER_OPTIONS $IOSERVER_EXTRA --logging_config 'logging.yaml'\n\nif( $USE_SHMEM == 1 ) $GEOSBIN/RmShmKeys_sshmpi.csh >& /dev/null\n\nif( -e EGRESS ) then\n   set rc = 0\nelse\n   set rc = -1\nendif\necho GEOSgcm Run Status: $rc\n\n# Reset OpenMP Threads to 1\nsetenv OMP_NUM_THREADS 1\n./strip GWD_GridComp.rc\nsed -i -e \"s|TRUE|FALSE|g\" GWD_GridComp.rc\n"}}


**ChatGSFC**
Excellent! I can see this is a GEOS GCM (General Circulation Model) setup system. Let me analyze these legacy scripts and map them to our modern architecture.


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_WTHWzSCwTW2BvA0a2-jGEg","name":"file_search","args":"{\"query\":\"AGCM atmospheric resolution IM JM LM cube sphere grid\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.5095\nContent: if( $HRCODE != 'c12'   & \\\n    $HRCODE != 'c24'   & \\\n    $HRCODE != 'c48'   & \\\n    $HRCODE != 'c90'   & \\\n    $HRCODE != 'c180'  & \\\n    $HRCODE != 'c360'  & \\\n    $HRCODE != 'c720'  & \\\n    $HRCODE != 'c1120' & \\\n    $HRCODE != 'c1440' & \\\n    $HRCODE != 'c2880' & \\\n    $HRCODE != 'c5760' & \\\n    $HRCODE != 'c270'  & \\\n    $HRCODE != 'c540'  & \\\n    $HRCODE != 'c1080' & \\\n    $HRCODE != 'c1536' & \\\n    $HRCODE != 'c2160' ) goto HRCODE\n\nset Resolution = $HRCODE\n\nset DYCORE  = FV3\nset AGCM_NF = 6\nset GRID_TYPE = \"Cubed-Sphere\"\nif (`echo $Resolution[1] | cut -b1` == \"c\" ) then\n   set  AGCM_IM = $Resolution[1]\nelse\n   set  AGCM_IM = \"c$Resolution[1]\"\nendif\n\n# We make a variable here so we can easily discriminate for CS ocean support below\nif ( $AGCM_IM == 'c12' || $AGCM_IM == 'c24' || $AGCM_IM == 'c48' ) then\n   set LOW_ATM_RES = TRUE\nelse\n   set LOW_ATM_RES = FALSE\nendif\n\n# These are superfluous for GCM, but needed for SCM (considered latlon)\nset LATLON_AGCM = \"#DELETE\"\nset CUBE_AGCM = \"\"\n\necho \"Enter the Atmospheric Model ${C1}Vertical Resolution${CN}: ${C2}LM${CN} (Default: 181)\"\nset   AGCM_LM = $<\nif( .$AGCM_LM == . ) then\n  set AGCM_LM = 181\nendif\n\n\n#######################################################################\n#                 Choose microphysics option\n#######################################################################\n\nASKMP:\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.4595\nContent: HRCODE:\necho \"Enter the ${C1}Atmospheric Horizontal Resolution${CN} code:\"\necho \"--------------------------------------\"\necho \"            Cubed-Sphere\"\necho \"--------------------------------------\"\necho \"   ${C2}c12  -- 8    deg (${C1}750.0    km${C2}) ${CN}\"\necho \"   ${C2}c24  -- 4    deg (${C1}375.0    km${C2}) ${CN}\"\necho \"   ${C2}c48  -- 2    deg (${C1}187.5    km${C2}) ${CN}\"\necho \"   ${C2}c90  -- 1    deg (${C1}100.0    km${C2}) ${CN}\"\necho \"   ${C2}c180 -- 1/2  deg (${C1} 50.0    km${C2}) ${CN}\"\necho \"   ${C2}c360 -- 1/4  deg (${C1} 25.0    km${C2}) ${CN} \"\necho \"   ${C2}c720 -- 1/8  deg (${C1} 12.5    km${C2}) ${CN}\"\necho \"   ${C2}c1120 - 1/12 deg (${C1}  8.0    km${C2}) ${CN}\"\necho \"   ${C2}c1440 - 1/16 deg (${C1}  6.25   km${C2}) ${CN}\"\necho \"   ${C2}c2880 - 1/32 deg (${C1}  3.125  km${C2}) ${CN}\"\necho \"   ${C2}c5760 - 1/64 deg (${C1}  1.5625 km${C2}) ${CN}\"\necho \"   ${C2}         CONUS Stretched Grids                \"\necho \"   ${C2}c270 -- (${C1} 16.0 -100 km${C2}) ${CN} \"\necho \"   ${C2}c540 -- (${C1}  8.0 - 50 km${C2}) ${CN} \"\necho \"   ${C2}c1080 - (${C1}  4.0 - 25 km${C2}) ${CN} \"\necho \"   ${C2}c1536 - (${C1}  2.0 - 20 km${C2}) ${CN} \"\necho \"   ${C2}c2160 - (${C1}  2.0 - 12 km${C2}) ${CN} \"\necho \" \"\nset HRCODE = `echo $<`\nset HRCODE = `echo $HRCODE | tr \"[:upper:]\" \"[:lower:]\"`\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.4437\nContent: set LATLON_OGCM = \"\"\n        set CUBE_OGCM = \"#DELETE\"\n        set OSTIA    = \"\"\n        set DATAOCEAN = \"\"\n    endif\n    if( $HRCODE == 'o3' ) then\n        set Resolution = `echo 2880 1440`\n        set OGCM_IM  = $Resolution[1]\n        set OGCM_JM  = $Resolution[2]\n        set OGCM_GRID_TYPE = LatLon\n        set OGCM_NF = 1\n        set LATLON_OGCM = \"\"\n        set CUBE_OGCM = \"#DELETE\"\n        set OCEAN_TAG = Ostia\n        set SSTNAME  = OSTIA_REYNOLDS\n        set OCEANOUT = \"2880x1440\"\n        set SSTFILE  = dataoceanfile_OSTIA_REYNOLDS_SST.${OGCM_IM}x${OGCM_JM}.\\${YEAR}.data\n        set ICEFILE  = dataoceanfile_OSTIA_REYNOLDS_ICE.${OGCM_IM}x${OGCM_JM}.\\${YEAR}.data\n        set KPARFILE = SEAWIFS_KPAR_mon_clim.${OGCM_IM}x${OGCM_JM}\n        set OGRIDTYP = \"DE\"\n        set OSTIA    = \"\"\n        set DATAOCEAN = \"\"\n    endif\n    if( $HRCODE == 'cs' ) then\n        if( $LOW_ATM_RES == 'TRUE') then\n             echo \"Error: Cubed-Sphere Ocean with ${AGCM_IM} not currently supported. Must be c90 or higher\"\n             exit 7\n        endif\n        set OGCM_IM  = `echo $AGCM_IM | cut -b2-`\n        set OGCM_JM  = `expr $OGCM_IM \\* 6`\n        set Resolution = `echo $OGCM_IM $OGCM_JM`\n        set OGCM_IM  = $Resolution[1]\n        set OGCM_JM  = $Resolution[2]\n        set OGCM_GRID_TYPE = Cubed-Sphere\n        set OGCM_NF = 6\n        set LATLON_OGCM = \"#DELETE\"\n        set CUBE_OGCM = \"\"\n        set DATAOCEAN = \"#DELETE\"\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.4135\nContent: else if ( \"$OCNMODEL\" == \"MOM6\" ) then\n       # For MOM6 we currently have only 3 allowed ocean resolutions based on the\n       # atmospheric resolution. The allowed are:\n       #\n       # Atm Res  Atm NXxNY  Atm IMxJM  Ocean NXxNY  Ocean IMxJM  Ocean LM\n       # -------  ---------  ---------  -----------  -----------  --------\n       # c12      1x6        12x72      3x2          72x36        50\n       # c90      5x36       90x540     90x2         540x458      50\n       # c180     30x36      180x1080   36x30        1440x1080    75\n       #\n       # See https://github.com/GEOS-ESM/GEOSgcm/wiki/Coupled-model-configurations-(GEOS-MOM6)\n\n       if ( $AGCM_IM == \"c12\" ) then\n          set OGCM_NX = 3\n          set OGCM_NY = 2\n          set OGCM_IM = 72\n          set OGCM_JM = 36\n          set OGCM_LM = 50\n       else if ( $AGCM_IM == \"c90\" ) then\n          set OGCM_NX = 90\n          set OGCM_NY = 2\n          set OGCM_IM = 540\n          set OGCM_JM = 458\n          set OGCM_LM = 50\n       else if ( $AGCM_IM == \"c180\" ) then\n          set OGCM_NX = 36\n          set OGCM_NY = 30\n          set OGCM_IM = 1440\n          set OGCM_JM = 1080\n          set OGCM_LM = 75\n       else\n          echo\n          echo \"ERROR: MOM6 is currently only supported for c12, c90, and c180 atmospheric resolutions\"\n          exit 1\n       endif\n    endif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.4054\nContent: # Coupled Ocean Resolution\n    # ------------------------\n    CORSLV:\n    if( \"$OCNMODEL\" == \"MIT\" ) then\n        if ( $AGCM_IM != \"c90\" ) then\n            echo \"You MUST select c90 atmospheric resolution for MIT ocean!\"\n            exit 1\n        endif\n        set OGRIDTYP = \"MITLLC\"\n        set OGCM_JM = 15\n        set OGCM_IM = `expr $OGCM_JM \\* 360`\n\n    else if ( $OCEAN_NAME == \"MOM\" ) then\n        set Resolution = `echo 360 200`\n        echo \"Enter the Ocean Lat/Lon ${C1}Horizontal Resolution${CN}: ${C2}IM JM${CN} (Default:\" $Resolution\")\"\n        set Resolution = `echo $<`\n        set num = $#Resolution\n        if( $num == 2 ) then\n           set OGCM_IM = $Resolution[1]\n           set OGCM_JM = $Resolution[2]\n        else\n           set Resolution = `echo 360 200`\n\n           if( $num == 0 ) then\n              set OGCM_IM = $Resolution[1]\n              set OGCM_JM = $Resolution[2]\n           else\n              goto CORSLV\n           endif\n        endif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file5 (gcm_run.txt)\nRelevance: 0.2687\nContent: #!/bin/csh -f\n\n#######################################################################\n#                     Batch Parameters for Run Job\n#######################################################################\n\n#{{ BATCH_TIME }}{{ RUN_T }}\n#{{ RUN_P }}\n#{{ BATCH_JOBNAME }}{{ RUN_N }}\n#{{ RUN_Q }}\n#{{ BATCH_GROUP }}\n#{{ BATCH_JOINOUTERR }}\n#@BATCH_NAME -o gcm_run.o@RSTDATE\n\n#######################################################################\n#                         System Settings\n#######################################################################\n\numask 022\n\nlimit stacksize unlimited\n\n#######################################################################\n#           Architecture Specific Environment Variables\n#######################################################################\n\nsetenv ARCH `uname`\n\nsetenv SITE             {{ SITE }}\nsetenv GEOSDIR          {{ GEOSDIR }}\nsetenv GEOSBIN          {{ GEOSBIN }}\nsetenv GEOSETC          {{ GEOSETC }}\nsetenv GEOSUTIL         {{ GEOSSRC }}\n\nsource $GEOSBIN/g5_modules\nsetenv {{ LD_LIBRARY_PATH_CMD }} \"${LD_LIBRARY_PATH}:${GEOSDIR}/lib\"\n# We only add BASEDIR to the {{ LD_LIBRARY_PATH_CMD }} if BASEDIR is defined (i.e., not running with Spack)\nif ( $?BASEDIR ) then\n    setenv {{ LD_LIBRARY_PATH_CMD }} \"${{'{'}}{{LD_LIBRARY_PATH_CMD}}{{'}'}}:${BASEDIR}/${ARCH}/lib\"\n    setenv PATH \"${PATH}:${BASEDIR}/${ARCH}/bin\"\nendif\n\nsetenv RUN_CMD \"{{ RUN_CMD }}\"\n\nsetenv GCMVER `cat $GEOSETC/.AGCM_VERSION`\necho   VERSION: $GCMVER\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.2446\nContent: if( $AGCM_LM  != 72 ) then\n    set files = `/bin/ls  *.yaml`\n    foreach file ($files)\n      cp $file dummy\n      cat dummy | sed -e \"s|/L72/|/L${AGCM_LM}/|g\" | sed -e \"s|z72|z${AGCM_LM}|g\" > $file\n    end\n\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.2423\nContent: endif # is TSE_TMPDIR defined\n\ncd $SCRDIR\n\n#######################################################################\n#                   Set Experiment Run Parameters\n#######################################################################\n\nset       NX  = `grep '^\\s*NX:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset       NY  = `grep '^\\s*NY:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_IM  = `grep '^\\s*AGCM_IM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_JM  = `grep '^\\s*AGCM_JM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_LM  = `grep '^\\s*AGCM_LM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_IM  = `grep '^\\s*OGCM\\.IM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_JM  = `grep '^\\s*OGCM\\.JM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n{{ COUPLED }} set  OGCM_LM  = `grep '^\\s*OGCM\\.LM:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NX  = `grep '^\\s*OGCM\\.NX:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NY  = `grep '^\\s*OGCM\\.NY:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n\n# Calculate number of cores/nodes for IOSERVER\n# --------------------------------------------\n\nset USE_IOSERVER      = {{ USE_IOSERVER }}\nset NUM_OSERVER_NODES = `grep '^\\s*IOSERVER_NODES:'  $HOMDIR/AGCM.rc | cut -d: -f2`\nset NUM_BACKEND_PES   = `grep '^\\s*NUM_BACKEND_PES:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.2408\nContent: # Set OMP_NUM_THREADS\n# -------------------\nsetenv OMP_NUM_THREADS 1\nif ($OMP_NUM_THREADS > 1) then\n  setenv OMP_STACKSIZE 16M\n  setenv KMP_AFFINITY compact\n  echo OMP_STACKSIZE    $OMP_STACKSIZE\n  echo KMP_AFFINITY     $KMP_AFFINITY\n  ./strip GWD_GridComp.rc\n  sed -i -e \"s|FALSE|TRUE|g\" GWD_GridComp.rc\nendif\necho OMP_NUM_THREADS $OMP_NUM_THREADS\n\n# Run GEOSgcm.x\n# -------------\nif( $USE_SHMEM == 1 ) $GEOSBIN/RmShmKeys_sshmpi.csh >& /dev/null\n\nif( $USE_IOSERVER == 1 ) then\n   set IOSERVER_OPTIONS = \"--npes_model $MODEL_NPES --nodes_output_server $NUM_OSERVER_NODES\"\n   set IOSERVER_EXTRA   = \"--oserver_type multigroup --npes_backend_pernode $NUM_BACKEND_PES\"\nelse\n   set IOSERVER_OPTIONS = \"\"\n   set IOSERVER_EXTRA   = \"\"\nendif\n\n{{ SINGULARITY_BUILD }} {{ OCEAN_PRELOAD }} $RUN_CMD $TOTAL_PES $SINGULARITY_RUN $GEOSEXE $IOSERVER_OPTIONS $IOSERVER_EXTRA --logging_config 'logging.yaml'\n{{ NATIVE_BUILD }} {{ OCEAN_PRELOAD }} {{ SEVERAL_TRIES }} $RUN_CMD $TOTAL_PES $GEOSEXE $IOSERVER_OPTIONS $IOSERVER_EXTRA --logging_config 'logging.yaml'\n\nif( $USE_SHMEM == 1 ) $GEOSBIN/RmShmKeys_sshmpi.csh >& /dev/null\n\nif( -e EGRESS ) then\n   set rc = 0\nelse\n   set rc = -1\nendif\necho GEOSgcm Run Status: $rc\n\n# Reset OpenMP Threads to 1\nsetenv OMP_NUM_THREADS 1\n./strip GWD_GridComp.rc\nsed -i -e \"s|TRUE|FALSE|g\" GWD_GridComp.rc\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.2380\nContent: setenv RUN_CMD \"{{ RUN_CMD }}\"\n\nsetenv GCMVER `cat $GEOSETC/.AGCM_VERSION`\necho   VERSION: $GCMVER\n\n#######################################################################\n#             Experiment Specific Environment Variables\n#######################################################################\n\n\nsetenv  EXPID   {{ EXPID }}\nsetenv  EXPDIR  {{ EXPDIR }}\nsetenv  HOMDIR  {{ HOMDIR }}\n\nsetenv  RSTDATE @RSTDATE\nsetenv  GCMEMIP @GCMEMIP\n\n#######################################################################\n#                 Create Experiment Sub-Directories\n#######################################################################\n\nif (! -e $EXPDIR/restarts   ) mkdir -p $EXPDIR/restarts\nif (! -e $EXPDIR/holding    ) mkdir -p $EXPDIR/holding\nif (! -e $EXPDIR/archive    ) mkdir -p $EXPDIR/archive\nif (! -e $EXPDIR/post       ) mkdir -p $EXPDIR/post\nif (! -e $EXPDIR/plot       ) mkdir -p $EXPDIR/plot\n\nif( $GCMEMIP == TRUE ) then\n    if (! -e $EXPDIR/restarts/$RSTDATE ) mkdir -p $EXPDIR/restarts/$RSTDATE\n    set SCRDIR_NAME = scratch.$RSTDATE\nelse\n    set SCRDIR_NAME = scratch\nendif\n\n# Handling of TSE_TMPDIR\n# ----------------------\n#\n# TSE_TMPDIR only exists at NCCS so first we check if it is defined\n\nif ( $?TSE_TMPDIR ) then\n\n   # Next, we might not want to always use TSE_TMPDIR as the scratch\n   # if we need a permanent scratch directory for debugging or other\n   # purposes. So we can set a flag USE_TSE_TMPDIR to TRUE if we want\n   # and we default to TRUE\n"}}


**ChatGSFC**
Perfect! Now I can analyze these legacy scripts and map them to our modern architecture. Let me extract the key patterns:

## Analysis of Legacy gcm_setup.txt

### Key Configuration Parameters Collected:


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_aIc9XjoCRQOrYqypMZmqkg","name":"file_search","args":"{\"query\":\"JOB_SGMT HEARTBEAT simulation time duration segment\"}","type":"tool_call","progress":1,"output":"File: gcm_run.txt\nAnchor: \\ue202turn0file0 (gcm_run.txt)\nRelevance: 0.4320\nContent: # Establish safe default number of OpenMP threads\n# -----------------------------------------------\n{{ MIT }} # ---------------------------------------------------\n{{ MIT }} # For MITgcm restarts - before running GEOSgcm.x\n{{ MIT }} # ---------------------------------------------------\n{{ MIT }}\n{{ MIT }} # set time interval for segment in seconds\n{{ MIT }}\n{{ MIT }} set yearc  = `echo $nymdc | cut -c1-4`\n{{ MIT }} set monthc = `echo $nymdc | cut -c5-6`\n{{ MIT }} set dayc   = `echo $nymdc | cut -c7-8`\n{{ MIT }} set hourc  = `echo $nhmsc | cut -c1-2`\n{{ MIT }} set minutec = `echo $nhmsc | cut -c3-4`\n{{ MIT }} set secondc = `echo $nhmsc | cut -c5-6`\n{{ MIT }}\n{{ MIT }} set yearf  = `echo $nymdf | cut -c1-4`\n{{ MIT }} set monthf = `echo $nymdf | cut -c5-6`\n{{ MIT }} set dayf   = `echo $nymdf | cut -c7-8`\n{{ MIT }} set hourf  = `echo $nhmsf | cut -c1-2`\n{{ MIT }} set minutef = `echo $nhmsf | cut -c3-4`\n{{ MIT }} set secondf = `echo $nhmsf | cut -c5-6`\n{{ MIT }}\n{{ MIT }} set yearf = `echo $nymdf | cut -c1-4`\n{{ MIT }}\n{{ MIT }} set time1 = `date -u -d \"${yearc}-${monthc}-${dayc}T${hourc}:${minutec}:${secondc}\" \"+%s\"`\n{{ MIT }} set time2 = `date -u -d \"${yearf}-${monthf}-${dayf}T${hourf}:${minutef}:${secondf}\" \"+%s\"`\n{{ MIT }}\n{{ MIT }}      @ mitdt = $time2 - $time1\n{{ MIT }} echo \"Segment time: $mitdt\"\n{{ MIT }}\n{{ MIT }}\n{{ MIT }} # Set-up MITgcm run directory\n{{ MIT }} if (! -e mitocean_run) mkdir -p mitocean_run\n{{ MIT }} cd mitocean_run\n{{ MIT }}\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.4196\nContent: ASKHB:\necho \"Enter ${C1}HEARTBEAT_DT${CN} to use\"\necho \"   ${C2}1. Hit ENTER to use the recommended default of ${DT} ${CN}\"\necho \"   ${C2}2. Type an integer (in seconds) to overide the default value ${CN}\"\n\nset    HEARTBEAT =  $<\nif(  .$HEARTBEAT == . ) then\n   set HEARTBEAT =  $DT\nelse\n   set HEARTBEAT = `echo $HEARTBEAT | awk '{print ($0+0)}'`\n   if ( ! $HEARTBEAT > 0 ) then\n      echo\n      echo \"${C1}HEARTBEAT${CN} must be a valid integer using one of the options below!\"\n      goto ASKHB\n   endif\nendif\n\nset DT = $HEARTBEAT\n\n# For now, in a coupled run, the ocean model must have the same time step as the atmosphere\nif( \"$OGCM\" == \"TRUE\" ) then\n   set OCEAN_DT = $HEARTBEAT\nendif\n\n#######################################################################\n#                    Create Desired HISTORY template\n#######################################################################\n\nonintr TRAP\n\n    set check =  FALSE\nwhile( $check == FALSE )\n\n  echo \"Enter the filename of the ${C1}HISTORY template${CN} to use\"\n  echo \"-----------------------------------------------------------\"\n  echo \"As ${OCNMODEL} was chosen, the default HISTORY Template is ${C2}${DEFAULT_HISTORY_TEMPLATE}${CN}\"\n  echo \"  1. Hit ENTER to use the default HISTORY template (${C2}${DEFAULT_HISTORY_TEMPLATE}${CN}) or\"\n  echo \"  2. Type the full path of the HISTORY template to use\"\n\n  set   HISTORY_TEMPLATE  = $<\n  if( .$HISTORY_TEMPLATE == . ) then\n     set HISTORY_TEMPLATE = ${DEFAULT_HISTORY_TEMPLATE}\n  endif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file2 (gcm_run.txt)\nRelevance: 0.3303\nContent: {{ MIT }} if (! -e mitocean_run) mkdir -p mitocean_run\n{{ MIT }} cd mitocean_run\n{{ MIT }}\n{{ MIT }} # link mit configuration and initialization files\n{{ MIT }} ln -sf $EXPDIR/mit_input/* .\n{{ MIT }} # link mitgcm restarts if exist\n{{ MIT }} /bin/ln -sf $EXPDIR/restarts/pic* .\n{{ MIT }} # make an archive folder for mitgcm run\n{{ MIT }} mkdir $EXPDIR/mit_output\n{{ MIT }}\n{{ MIT }} # Calculate segment time steps\n{{ MIT }} set mit_nTimeSteps = `cat ${SCRDIR}/AGCM.rc | grep OGCM_RUN_DT: | cut -d: -f2 | tr -s \" \" | cut -d\" \" -f2`\n{{ MIT }} @ mit_nTimeSteps = ${mitdt} / $mit_nTimeSteps\n{{ MIT }}\n{{ MIT }} #change namelist variables in data - nTimeSteps, chkptFreq and monitorFreq\n{{ MIT }} sed -i \"s/nTimeSteps.*/nTimeSteps       = ${mit_nTimeSteps},/\" data\n{{ MIT }} sed -i \"s/chkptFreq.*/chkptFreq        = ${mitdt}.0,/\" data\n{{ MIT }} sed -i \"s/pChkptFreq.*/pChkptFreq        = ${mitdt}.0,/\" data\n{{ MIT }} # get nIter0\n{{ MIT }}\n{{ MIT }} if (! -e ${EXPDIR}/restarts/MITgcm_restart_dates.txt ) then\n{{ MIT }}   set nIter0 = `grep nIter0 data | tr -s \" \" | cut -d\"=\" -f2 | cut -d\",\" -f1 | awk '{$1=$1;print}'`\n{{ MIT }} else\n{{ MIT }}   set nIter0 = `grep \"$nymdc $nhmsc\" ${EXPDIR}/restarts/MITgcm_restart_dates.txt | cut -d\" \" -f5`\n{{ MIT }}   if ( $nIter0 == \"\" ) then\n{{ MIT }}     echo \"No ocean restart file for $nymdc $nhmsc, exiting\"\n{{ MIT }}     echo \"If this is a new initialized experiment, delete:\"\n{{ MIT }}     echo \"${EXPDIR}/restarts/MITgcm_restart_dates.txt\"\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.3105\nContent: else\n\n   set  GOCART          = \"#\"\n   set  HIST_GOCART     = \"#DELETE\"\n\nendif\n\n# Emission Files\n# --------------\nEMISSIONS:\n     set   EMISSIONS = ''\n     echo \"Enter the GOCART ${C1}Emission Files${CN} to use: ${C2}AMIP${CN} (Default) or ${C2}OPS${CN}:\"\n     set   EMISSIONS = $<\n     if( .$EMISSIONS == . ) then\n     set   EMISSIONS = AMIP\n     else\n     set   EMISSIONS = `echo   $EMISSIONS | tr \"[:lower:]\" \"[:upper:]\"`\n     if(  $EMISSIONS != OPS & $EMISSIONS != AMIP) then\n     echo\n     echo \"${C1}Emission Files${CN} must be equal to:  ${C2}AMIP${CN} or ${C2}OPS${CN}!\"\n     goto EMISSIONS\n     else\n     echo\n     endif\n     endif\n\n     set EMISSIONS = ${EMISSIONS}_EMISSIONS\n\n     # Fix up the linkbcs species.data\n     # NOTE: If OPS is selected, EMISSIONS is blanked\n     if(  $EMISSIONS == OPS_EMISSIONS ) then\n        set OPS_SPECIES = ''\n        set PCHEM_CLIM_YEARS = 1\n        set OX_RELAXTIME = 0.00\n     else\n        set MERRA2OX_SPECIES = ''\n        set PCHEM_CLIM_YEARS = 39\n        set OX_RELAXTIME = 259200.\n     endif\n\nendif # DATA_ATMOS\n\n# RATS Provider\n# -------------\nset  RATS_PROVIDER   = PCHEM\n\n# Additional RATS settings for specific GHGs\n# ------------------------------------------\nset CH4_PROVIDER     = none\nset CO2_PROVIDER     = none\n\n#######################################################################\n#                  Confirm HEARTBEAT time for the model\n#######################################################################\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file4 (gcm_run.txt)\nRelevance: 0.2987\nContent: /bin/mv CAP.rc CAP.rc.orig\nawk '{$1=$1};1' < CAP.rc.orig > CAP.rc\n\n# Set Time Variables for Current_(c), Ending_(e), and Segment_(s) dates\n# ---------------------------------------------------------------------\nset nymdc = `awk '{print $1}' cap_restart`\nset nhmsc = `awk '{print $2}' cap_restart`\nset nymde = `grep '^\\s*END_DATE:' CAP.rc | cut -d: -f2 | awk '{print $1}'`\nset nhmse = `grep '^\\s*END_DATE:' CAP.rc | cut -d: -f2 | awk '{print $2}'`\nset nymds = `grep '^\\s*JOB_SGMT:' CAP.rc | cut -d: -f2 | awk '{print $1}'`\nset nhmss = `grep '^\\s*JOB_SGMT:' CAP.rc | cut -d: -f2 | awk '{print $2}'`\n\n# Compute Time Variables at the Finish_(f) of current segment\n# -----------------------------------------------------------\nset nyear   = `echo $nymds | cut -c1-4`\nset nmonth  = `echo $nymds | cut -c5-6`\nset nday    = `echo $nymds | cut -c7-8`\nset nhour   = `echo $nhmss | cut -c1-2`\nset nminute = `echo $nhmss | cut -c3-4`\nset nsec    = `echo $nhmss | cut -c5-6`\n       @ dt = $nsec + 60 * $nminute + 3600 * $nhour + 86400 * $nday\n\nset nymdf = $nymdc\nset nhmsf = $nhmsc\nset date  = `$GEOSBIN/tick $nymdf $nhmsf $dt`\nset nymdf =  $date[1]\nset nhmsf =  $date[2]\nset year  = `echo $nymdf | cut -c1-4`\nset month = `echo $nymdf | cut -c5-6`\nset day   = `echo $nymdf | cut -c7-8`\n\n     @  month = $month + $nmonth\nwhile( $month > 12 )\n     @  month = $month - 12\n     @  year  = $year  + 1\nend\n     @  year  = $year  + $nyear\n     @ nymdf  = $year * 10000 + $month * 100 + $day\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file5 (gcm_run.txt)\nRelevance: 0.2955\nContent: if ($rc == 0) then\n\n$GEOSUTIL/post/gcmpost.script -source $EXPDIR -movefiles\n\nif( $FSEGMENT != 00000000 ) then\n     set REPLAY_BEG_DATE = `grep '^\\s*BEG_REPDATE:' $HOMDIR/CAP.rc | cut -d: -f2`\n     set REPLAY_END_DATE = `grep '^\\s*END_REPDATE:' $HOMDIR/CAP.rc | cut -d: -f2`\n     set nday            = `echo $FSEGMENT | bc`\n         @ dt  = 10800 - 86400 * $nday\n     set date  = `$GEOSBIN/tick $nymdc $nhmsc $dt`\n     set nymdz =  $date[1]\n     set nhmsz =  $date[2]\n\n     if( $nymdz >= ${REPLAY_BEG_DATE} & \\\n         $nymdz <= ${REPLAY_END_DATE} ) then\n         setenv CYCLED .TRUE.\n         $EXPDIR/forecasts/gcm_forecast.setup $nymdz $nymdz $nday TRUE\n     endif\nendif\n\nendif\n\n#######################################################################\n#                         Update Iteration Counter\n#######################################################################\n\nset enddate = `echo  $END_DATE | cut -c1-8`\nset capdate = `cat cap_restart | cut -c1-8`\n\nif ( $capdate < $enddate ) then\n@ counter = $counter    + 1\nelse\n@ counter = ${NUM_SGMT} + 1\nendif\n\nif ($rc != 0) then\n  @ counter = ${NUM_SGMT} + 1\nendif\n\nend   # end of segment loop; remain in $SCRDIR\n\n#######################################################################\n#                              Re-Submit Job\n#######################################################################\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.2815\nContent: /bin/mv ww3_multi.nml ww3_multi.nml.tmp\n    cat ww3_multi.nml.tmp | sed -e \"s?$oldstring?$newstring?g\" > ww3_multi.nml\n    /bin/rm ww3_multi.nml.tmp\n\n    # set end date\n    set oldstring =  `grep '^\\s*DOMAIN%STOP' ww3_multi.nml`\n    set newstring =  \"DOMAIN%STOP = '${nymde} ${nhmse}'\"\n\n    /bin/mv ww3_multi.nml ww3_multi.nml.tmp\n    cat ww3_multi.nml.tmp | sed -e \"s?$oldstring?$newstring?g\" > ww3_multi.nml\n    /bin/rm ww3_multi.nml.tmp\nendif\n\n{{ COUPLED }}# gcm_setup will make sure AGCM.rc, MOM_override and CICE6 use a Ocean DT\n{{ COUPLED }}# consistent with CAP.rc HEARTBEAT_DT. But a user might change the\n{{ COUPLED }}# HEARTBEAT_DT in CAP.rc at run time, so we need to update the dt in\n{{ COUPLED }}# the other files\n\n{{ COUPLED }}set HEARTBEAT_DT = `grep '^\\s*HEARTBEAT_DT:' CAP.rc | cut -d: -f2 | awk '{print $1}'`\n\n{{ COUPLED }} sed -i -e \"s/OGCM_RUN_DT: [0-9]\\+\\(\\.[0-9]\\+\\)\\?/OGCM_RUN_DT: $HEARTBEAT_DT/g\" AGCM.rc\n{{ MOM5 }} sed -i -e \"s/dt_cpld = [0-9]\\+\\(\\.[0-9]\\+\\)\\?,/dt_cpld = $HEARTBEAT_DT,/g\" \\\n{{ MOM5 }}        -e \"s/dt_atmos = [0-9]\\+\\(\\.[0-9]\\+\\)\\?,/dt_atmos = $HEARTBEAT_DT,/g\" MOM_override\n{{ MOM6 }} sed -i -e \"s/DT = [0-9]\\+\\(\\.[0-9]\\+\\)\\?/DT = $HEARTBEAT_DT/g\" \\\n{{ MOM6 }}        -e \"s/DT_THERM = [0-9]\\+\\(\\.[0-9]\\+\\)\\?/DT_THERM = $HEARTBEAT_DT/g\" MOM_override\n{{ CICE6 }} sed -i -E \"s/^([[:space:]]*dt[[:space:]]*=[[:space:]]*)[0-9]+(\\.[0-9]+)?/\\1${HEARTBEAT_DT}/\" ice_in\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file7 (gcm_setup.txt)\nRelevance: 0.2091\nContent: setenv MOVE_P  \"SBATCH --ntasks=1\"                                           # PE Configuration for gcm_moveplot.j\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file8 (gcm_setup.txt)\nRelevance: 0.2060\nContent: setenv    MOVE_P  \"SBATCH --ntasks=1\"                                           # PE Configuration for gcm_moveplot.j\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file9 (gcm_setup.txt)\nRelevance: 0.2058\nContent: setenv BOUNDARY_DIR \"\"\n\nif( $SITE == 'NAS' ) then\n              setenv BATCH_CMD \"qsub\"                 # PBS Batch command\n              setenv BATCH_GROUP \"PBS -W group_list=\" # PBS Syntax for GROUP\n              setenv BATCH_TIME \"PBS -l walltime=\"    # PBS Syntax for walltime\n              setenv BATCH_JOBNAME \"PBS -N \"          # PBS Syntax for job name\n              setenv BATCH_OUTPUTNAME \"PBS -o \"       # PBS Syntax for job output name\n              setenv BATCH_JOINOUTERR \"PBS -j oe -k oed\"  # PBS Syntax for joining output and error\n              setenv     RUN_FT \"6:00:00\"             # Wallclock Time   for gcm_forecast.j\n              setenv     RUN_T  \"8:00:00\"             # Wallclock Time   for gcm_run.j\n              setenv    POST_T  \"8:00:00\"             # Wallclock Time   for gcm_post.j\n              setenv    PLOT_T  \"8:00:00\"             # Wallclock Time   for gcm_plot.j\n              setenv ARCHIVE_T  \"8:00:00\"             # Wallclock Time   for gcm_archive.j\n              set QTYPE = \"normal\"                    # Queue to use\n\n              @ NPCUS = `echo \"($POST_NPES + $NCPUS_PER_NODE - 1)/$NCPUS_PER_NODE\" | bc`\n"}}


**User**
Are you done?


**ChatGSFC**
No, I apologize - I was still processing. Let me complete the full analysis now.


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_DWIttDcNTPOjP0CAt1qTsw","name":"file_search","args":"{\"query\":\"directory structure HOMDIR EXPDIR scratch restarts archive\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.4509\nContent: # EXP Directory (for Output Data and Restarts)\n# --------------------------------------------\n    set check =  FALSE\nwhile( $check == FALSE )\n  if( -e $HOME/.EXPDIRroot ) then\n         set EXPDIRroot = `cat $HOME/.EXPDIRroot`\n  else\n         set EXPDIRroot = $WRKDIR\n  endif\n  setenv EXPDIR_def $EXPDIRroot/$EXPID\n  echo \"\"\n  echo \"Enter Desired Location for the ${C1}EXPERIMENT${CN} Directory (to contain model output and restart files)\"\n  echo \"Hit ENTER to use Default Location:\"\n  echo \"----------------------------------\"\n  echo \"Default:  ${C2}${EXPDIR_def}${CN}\"\n  set   NUEXPDIR  = $<\n  if( .$NUEXPDIR != . ) then\n       setenv EXPDIR     $NUEXPDIR\n       setenv EXPDIR_def $NUEXPDIR\n  else\n       setenv EXPDIR  $EXPDIR_def\n  endif\n\n  if( \"$EXPID\" != `basename $EXPDIR` ) then\n       echo \"\\!\\! The ${C1}EXPERIMENT${CN} Directory MUST point to the ${C1}EXPID${CN}: ${C2}${EXPID}${CN}\"\n       echo \" \"\n  else\n      set check = TRUE\n  endif\nend\nmkdir -p $EXPDIR\n\n\n\n# Build HOME Root Directory\n# -------------------------\n@ n = 1\nset root = `echo $HOMDIR | cut -d / -f$n`\nwhile( .$root == . )\n@ n = $n + 1\nset root = `echo $HOMDIR | cut -d / -f$n`\nend\n\nset HOMDIRroot = ''\nwhile( $root != $EXPID )\nset HOMDIRroot = `echo ${HOMDIRroot}/${root}`\n@ n = $n + 1\nset root = `echo $HOMDIR | cut -d / -f$n`\nend\nif( -e $HOME/.HOMDIRroot ) /bin/rm $HOME/.HOMDIRroot\necho $HOMDIRroot > $HOME/.HOMDIRroot\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.4499\nContent: if ( ! -e $HOME/.HOMDIRroot || ! -e $HOME/.EXPDIRroot ) then\n   if ( -e $HOME/.HOMDIRroot && ! -e $HOME/.EXPDIRroot ) then\n      echo \"$HOME/.EXPDIRroot was not found.\"\n      echo \"Please run gcm_setup in non-clone mode at least once to use this script.\"\n      exit 1\n   else if ( ! -e $HOME/.HOMDIRroot && -e $HOME/.EXPDIRroot ) then\n      echo \"$HOME/.HOMDIRroot was not found.\"\n      echo \"Please run gcm_setup in non-clone mode at least once to use this script.\"\n      exit 1\n   else\n      echo \"$HOME/.HOMDIRroot and $HOME/.EXPDIRroot were not found.\"\n      echo \"Please run gcm_setup in non-clone mode at least once to use this script.\"\n      exit 1\n   endif\nendif\n\n# MAT There are two thoughts here. You can either place the clone in\n# the .HOMDIRroot/.EXPDIRroot, but that is only nice if you have one\n# single place you put all your experiments. What if you have lots of\n# directories? Instead, let us default to the directory root of the\n# cloned experiment if the cloned experiment is yours. If it isn't your\n# experiment you are cloning, then default to the values in the dotfile\n\nif ( $OLDUSER == $LOGNAME) then\n   set HOMDIRroot=`dirname $OLDHOMDIR`\n   set EXPDIRroot=`dirname $OLDEXPDIR`\nelse\n   set HOMDIRroot=`cat $HOME/.HOMDIRroot`\n   set EXPDIRroot=`cat $HOME/.EXPDIRroot`\nendif\n\necho \"Setting HOMDIR to $HOMDIRroot\"\necho \"Setting EXPDIR to $EXPDIRroot\"\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file2 (gcm_run.txt)\nRelevance: 0.4467\nContent: # TAR ARCHIVED RESTARTS\n# ---------------------\ncd $EXPDIR/restarts\nif( $FSEGMENT == 00000000 ) then\n        {{ DATAOCEAN }} tar cf  restarts.${edate}.tar $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.*\n        {{ COUPLED }} tar cvf  restarts.${edate}.tar $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.* RESTART.${edate}\n     /bin/rm -rf `/bin/ls -d -1     $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.*`\n        {{ COUPLED }} /bin/rm -rf RESTART.${edate}\nendif\n\n\n#######################################################################\n#               Move HISTORY Files to Holding Directory\n#######################################################################\n\n# Move current files to /holding\n# ------------------------------\ncd $SCRDIR\nforeach collection ( $collections )\n   /bin/mv `/bin/ls -1 *.${collection}.*` $EXPDIR/holding/$collection\nend\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.4155\nContent: echo \"Setting HOMDIR to $HOMDIRroot\"\necho \"Setting EXPDIR to $EXPDIRroot\"\n\nif ( -e $HOME/.GROUProot ) then\n   set GROUProot=`cat $HOME/.GROUProot`\n   echo \"Using account $GROUProot\"\nelse\n   echo \"$HOME/.GROUProot not found.\"\n   set GROUProot=`groups | awk '{print $1}'`\n   echo \"Based off of groups, setting account to $GROUProot\"\nendif\n\n# -----------------------------------------------\n# Find out if we are running the cube and/or OGCM\n# -----------------------------------------------\n\n# First we need to find out if we are running in coupled mode\n# To do this, we look for \"OCEAN_NAME\" in AGCM.rc:\n\nset OGCM = `grep \"OCEAN_NAME\" ${OLDHOMDIR}/AGCM.rc | wc -l`\n\nif ( $OGCM == 1 ) then\n   set OGCM = TRUE\n   # Now we need to find out if we are running MOM or MOM6 by looking\n   # at OCEAN_NAME: val and checking if it is MOM or MOM6\n   set OCNMODEL = `grep \"OCEAN_NAME\" ${OLDHOMDIR}/AGCM.rc | cut -d: -f2 | tr -d ' '`\n   set SEAICEMODEL = `grep \"SEAICE_NAME\" ${OLDHOMDIR}/AGCM.rc | cut -d: -f2 | tr -d ' '`\nelse if ( $OGCM == 0 ) then\n   set OGCM = FALSE\nelse\n   echo \"Found more than one OCEAN_NAME in ${OLDHOMDIR}/AGCM.rc\"\n   echo \"This is not allowed. Please fix this and try again.\"\n   exit 1\nendif\n\n# ------------------------------------------------\n# Set the new EXPDIR and HOMDIR based on the roots\n# ------------------------------------------------\nset  NEWEXPID=$EXPID\nset NEWEXPDIR=$EXPDIRroot/$NEWEXPID\nset NEWHOMDIR=$HOMDIRroot/$NEWEXPID\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.4120\nContent: if( -e $HOMDIR/$FILE ) set LOCDIR = $HOMDIR\nif( -e $EXPDIR/$FILE ) set LOCDIR = $EXPDIR\n\n/bin/rm -f $LOCDIR/$FILE.tmp\n/bin/mv -f $LOCDIR/$FILE $LOCDIR/$FILE.tmp\n    cat    $LOCDIR/$FILE.tmp | awk '{ if ( $1  !~ \"#DELETE\") { print } }' > $LOCDIR/$FILE\n/bin/rm -f $LOCDIR/$FILE.tmp\n\nend\n\nchmod   +x $HOMDIR/gcm_run.j\nchmod   +x $HOMDIR/gcm_forecast.setup\nchmod   +x $HOMDIR/gcm_regress.j\nchmod   +x $HOMDIR/gcm_post.j\nchmod   +x $HOMDIR/gcm_emip.setup\nchmod   +x $HOMDIR/linkbcs.tmpl\n\n#######################################################################\n#         Finalizing Experiment Directories and Chem Registry\n#######################################################################\n\n# Check for Experiment Sub-Directories\n# ------------------------------------\nif(! -e $EXPDIR/post      ) mkdir -p $EXPDIR/post\nif(! -e $EXPDIR/plot      ) mkdir -p $EXPDIR/plot\nif(! -e $EXPDIR/archive   ) mkdir -p $EXPDIR/archive\nif(! -e $EXPDIR/regress   ) mkdir -p $EXPDIR/regress\nif(! -e $EXPDIR/forecasts ) mkdir -p $EXPDIR/forecasts\n\nif( $OGCM == TRUE ) if(! -e $EXPDIR/RESTART ) mkdir -p $EXPDIR/RESTART\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file5 (gcm_setup.txt)\nRelevance: 0.4050\nContent: if ( $SEAICE_NAME == \"CICE6\" ) then\n      /bin/cp ${ETCDIR}/CICE6/cice6_app/${OGCM_IM}x${OGCM_JM}/ice_in ${TMPOCEANDIR}\n      set FILES = \"$FILES ice_in \"\n   endif\n\n   /bin/cp ${GEOSDEF}/coupled_diagnostics/g5lib/plotocn.j ${TMPOCEANDIR}\n   /bin/cp ${GEOSDEF}/coupled_diagnostics/g5lib/confocn.py ${TMPOCEANDIR}/__init__.py\n\nset FILES = \"$FILES      \\\n             input.nml   \\\n             diag_table  \\\n             plotocn.j   \\\n             __init__.py\"\n\nset FILES = `echo $FILES`\nendif\n\nset FILES = \"$FILES \\\n             fvcore_layout.rc\"\nset FILES = `echo $FILES`\n\necho \" \"\n\n# Operate on files in ETCDIR\n\nforeach FILE ($FILES)\n\n   /bin/rm -f $HOMDIR/tmpfile\n   /bin/rm -f $HOMDIR/$FILE\n\n   if ( $FILE == \"HISTORY.rc.tmpl\" ) then\n      cat            $TMPHIST > $HOMDIR/tmpfile\n   else if ( -e $BINDIR/$FILE ) then\n      cat       $BINDIR/$FILE > $HOMDIR/tmpfile\n   else if ( -e $ETCDIR/$FILE ) then\n      cat       $ETCDIR/$FILE > $HOMDIR/tmpfile\n   else if ( -e $TMPOCEANDIR/$FILE ) then\n      cat       $TMPOCEANDIR/$FILE > $HOMDIR/tmpfile\n   else\n      echo \"ERROR! Cannot find $FILE in $BINDIR or $ETCDIR!\"\n      exit 2\n   endif\n\n   sed -f $HOMDIR/sedfile $HOMDIR/tmpfile > $HOMDIR/$FILE\n\n   echo \"Creating ${C1}${FILE}${CN} for Experiment: $EXPID \"\n   chmod 755 $HOMDIR/$FILE\n\nend\n\n/bin/rm -f $HOMDIR/SETENV.commands\n\n/bin/rm -f $TMPHIST\n\necho $HOMDIR > $EXPDIR/.HOMDIR\necho \" \"\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.3687\nContent: #######################################################################\n#   Rename Final Checkpoints => Restarts for Next Segment and Archive\n#        Note: cap_restart contains the current NYMD and NHMS\n#######################################################################\n\nset edate  = e`awk '{print $1}' cap_restart`_`awk '{print $2}' cap_restart | cut -c1-2`z\n\n{{ COUPLED }} cp -r RESTART ${EXPDIR}/restarts/RESTART.${edate}\n{{ COUPLED }} cp RESTART/* INPUT\n\n# Move Intermediate Checkpoints to RESTARTS directory\n# ---------------------------------------------------\nset   checkpoints  =    `/bin/ls -1 *_checkpoint.*`\nif( $#checkpoints != 0 ) /bin/mv -f *_checkpoint.* ${EXPDIR}/restarts\n\n\n# Rename Final Checkpoints for Archive\n# ------------------------------------\n    set checkpoints = `/bin/ls -1 *_checkpoint`\nforeach checkpoint ($checkpoints)\n        set   chk_type = `/usr/bin/file -Lb --mime-type $checkpoint`\n            if ( $chk_type =~ \"application/octet-stream\" ) then\n                  set ext  = bin\n            else\n                  set ext  = nc4\n            endif\n       /bin/mv            $checkpoint      $EXPID.${checkpoint}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.$ext\n       $GEOSBIN/stripname _checkpoint _rst $EXPID.${checkpoint}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.$ext\nend\n\n\n# Remove Initial RESTARTS\n# -----------------------\nset restarts = `/bin/ls -1 *_rst`\n/bin/rm -f $restarts\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.3591\nContent: {{ COUPLED }} /bin/mkdir INPUT\n{{ COUPLED }} cp $EXPDIR/RESTART/* INPUT\n\n# Copy and Tar Initial Restarts to Restarts Directory\n# ---------------------------------------------------\nset edate = e`cat cap_restart | cut -c1-8`_`cat cap_restart | cut -c10-11`z\nset numrs = `/bin/ls -1 ${EXPDIR}/restarts/*${edate}* | wc -l`\nif($numrs == 0) then\n   foreach rst ( $rst_file_names )\n      if( -e $rst & ! -e ${EXPDIR}/restarts/$EXPID.${rst}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV} ) then\n            cp $rst ${EXPDIR}/restarts/$EXPID.${rst}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV} &\n      endif\n   end\n   wait\n{{ COUPLED }}    cp -r $EXPDIR/RESTART ${EXPDIR}/restarts/RESTART.${edate}\n   # WW3 restart file\n   if( $wavewatch ) then\n       set rst_ww3 = \"restart.ww3\"\n       if( -e ${rst_ww3} ) cp ${rst_ww3}  ${EXPDIR}/restarts/$EXPID.${rst_ww3}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}\n   endif\n   cd $EXPDIR/restarts\n      {{ DATAOCEAN }} tar cf  restarts.${edate}.tar $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}\n      {{ COUPLED }} tar cvf  restarts.${edate}.tar $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV} RESTART.${edate}\n     /bin/rm -rf `/bin/ls -d -1     $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}`\n     {{ COUPLED }} /bin/rm -rf RESTART.${edate}\n   cd $SCRDIR\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.3542\nContent: setenv RUN_CMD \"{{ RUN_CMD }}\"\n\nsetenv GCMVER `cat $GEOSETC/.AGCM_VERSION`\necho   VERSION: $GCMVER\n\n#######################################################################\n#             Experiment Specific Environment Variables\n#######################################################################\n\n\nsetenv  EXPID   {{ EXPID }}\nsetenv  EXPDIR  {{ EXPDIR }}\nsetenv  HOMDIR  {{ HOMDIR }}\n\nsetenv  RSTDATE @RSTDATE\nsetenv  GCMEMIP @GCMEMIP\n\n#######################################################################\n#                 Create Experiment Sub-Directories\n#######################################################################\n\nif (! -e $EXPDIR/restarts   ) mkdir -p $EXPDIR/restarts\nif (! -e $EXPDIR/holding    ) mkdir -p $EXPDIR/holding\nif (! -e $EXPDIR/archive    ) mkdir -p $EXPDIR/archive\nif (! -e $EXPDIR/post       ) mkdir -p $EXPDIR/post\nif (! -e $EXPDIR/plot       ) mkdir -p $EXPDIR/plot\n\nif( $GCMEMIP == TRUE ) then\n    if (! -e $EXPDIR/restarts/$RSTDATE ) mkdir -p $EXPDIR/restarts/$RSTDATE\n    set SCRDIR_NAME = scratch.$RSTDATE\nelse\n    set SCRDIR_NAME = scratch\nendif\n\n# Handling of TSE_TMPDIR\n# ----------------------\n#\n# TSE_TMPDIR only exists at NCCS so first we check if it is defined\n\nif ( $?TSE_TMPDIR ) then\n\n   # Next, we might not want to always use TSE_TMPDIR as the scratch\n   # if we need a permanent scratch directory for debugging or other\n   # purposes. So we can set a flag USE_TSE_TMPDIR to TRUE if we want\n   # and we default to TRUE\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.3519\nContent: set USE_TSE_TMPDIR = TRUE\n\n   # If we want to use TSE_TMPDIR as the scratch, we create a scratch\n   # directory under TSE_TMPDIR and link it to SCRDIR\n\n   if ( $USE_TSE_TMPDIR == TRUE ) then\n\n      # Finally, we should be careful as there is a possibility we\n      # could collide if two runs use the same TSE_TMPDIR (for example\n      # a packable job). So we use $SLURM_JOB_ID and, if defined,\n      # $SLURM_ARRAY_TASK_ID to create a unique scratch directory\n\n      set TSE_TMPDIR_NAME = $SLURM_JOB_ID\n      if ( $?SLURM_ARRAY_TASK_ID ) then\n         set TSE_TMPDIR_NAME = ${TSE_TMPDIR_NAME}_${SLURM_ARRAY_TASK_ID}\n      endif\n\n      setenv SCRDIR $TSE_TMPDIR/$TSE_TMPDIR_NAME/$SCRDIR_NAME\n\n      if ( -e $EXPDIR/$SCRDIR_NAME || -l $EXPDIR/$SCRDIR_NAME ) /bin/rm -rf $EXPDIR/$SCRDIR_NAME\n      if ( -e $SCRDIR ) /bin/rm -rf $SCRDIR\n      mkdir -p $SCRDIR\n      ln -s $SCRDIR $EXPDIR/$SCRDIR_NAME\n\n   else\n\n      # If USE_TSE_TMPDIR is FALSE, we create a scratch directory\n      # as we did before under the experiment directory\n\n      setenv SCRDIR $EXPDIR/$SCRDIR_NAME\n      if (-e $SCRDIR ) /bin/rm -rf $SCRDIR\n      mkdir -p $SCRDIR\n   endif # USE_TSE_TMPDIR\n\nelse\n\n   # If TSE_TMPDIR is not defined, we are not at NCCS and we have to\n   # act as we did before and create a scratch directory under the\n   # experiment directory\n\n   setenv SCRDIR $EXPDIR/$SCRDIR_NAME\n   if (-e $SCRDIR ) /bin/rm -rf $SCRDIR\n   mkdir -p $SCRDIR\n\nendif # is TSE_TMPDIR defined\n\ncd $SCRDIR\n"}}


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_5oju5867RpGOWK19VQcuGQ","name":"file_search","args":"{\"query\":\"batch queue SLURM PBS job submission NCPUS NPES cores nodes\"}","type":"tool_call","progress":1,"output":"File: gcm_run.txt\nAnchor: \\ue202turn0file0 (gcm_run.txt)\nRelevance: 0.5257\nContent: # Check for Over-Specification of CPU Resources\n# ---------------------------------------------\nif ($?SLURM_NTASKS) then\n   set  NCPUS = $SLURM_NTASKS\nelse if ($?PBS_NODEFILE) then\n   set  NCPUS = `cat $PBS_NODEFILE | wc -l`\nelse\n   set  NCPUS = NULL\nendif\n\n@ MODEL_NPES = $NX * $NY\n\nif ($?SLURM_NTASKS_PER_NODE) then\n   set NCPUS_PER_NODE = $SLURM_NTASKS_PER_NODE\nelse if ($?SLURM_CPUS_ON_NODE) then\n   set NCPUS_PER_NODE = $SLURM_CPUS_ON_NODE\nelse if ($?PBS_NODEFILE) then\n   # Get CPU count for the first node (assuming homogeneous cluster)\n   set NCPUS_PER_NODE = `sort $PBS_NODEFILE | uniq -c | head -1 | awk '{print $1}'`\nelse\n   # This is the default value if nothing is specified that is used\n   # for desktops and laptops from gcm_setup\n   set NCPUS_PER_NODE = {{ NCPUS_PER_NODE }}\nendif\n\nset NUM_MODEL_NODES=`echo \"scale=6;($MODEL_NPES / $NCPUS_PER_NODE)\" | bc | awk 'function ceil(x, y){y=int(x); return(x>y?y+1:y)} {print ceil($1)}'`\n\nif ( $NCPUS != NULL ) then\n\n   if ( $USE_IOSERVER == 1 ) then\n\n      @ TOTAL_NODES = $NUM_MODEL_NODES + $NUM_OSERVER_NODES\n      @ TOTAL_PES = $TOTAL_NODES * $NCPUS_PER_NODE\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.5014\nContent: else if( $SITE == 'NCCS' ) then\n              setenv BATCH_CMD \"sbatch\"                                                # SLURM Batch command\n              setenv BATCH_GROUP \"SBATCH --account=\"                                   # SLURM Syntax for account name\n              setenv BATCH_TIME \"SBATCH --time=\"                                       # SLURM Syntax for walltime\n              setenv BATCH_JOBNAME \"SBATCH --job-name=\"                                # SLURM Syntax for job name\n              setenv BATCH_OUTPUTNAME \"SBATCH --output=\"                               # SLURM Syntax for job output name\n              setenv BATCH_JOINOUTERR \"DELETE\"                                         # SLURM joins out and err by default\n              setenv     RUN_FT \"06:00:00\"                                             # Wallclock Time   for gcm_forecast.j\n              setenv     RUN_T  \"12:00:00\"                                             # Wallclock Time   for gcm_run.j\n              setenv    POST_T  \"8:00:00\"                                              # Wallclock Time   for gcm_post.j\n              setenv    PLOT_T  \"12:00:00\"                                             # Wallclock Time   for gcm_plot.j\n              setenv ARCHIVE_T  \"2:00:00\"                                              # Wallclock Time   for gcm_archive.j\n\n              @ NPCUS = `echo \"($POST_NPES + $NCPUS_PER_NODE - 1)/$NCPUS_PER_NODE\" | bc`\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.4936\nContent: setenv    RUN_Q   \"SBATCH --constraint=${MODEL}\"                                # batch queue name for gcm_run.j\n              setenv    RUN_P   \"SBATCH --nodes=${NODES} --ntasks-per-node=${NCPUS_PER_NODE}\" # PE Configuration for gcm_run.j\n              setenv    RUN_FP  \"SBATCH --nodes=${NODES} --ntasks-per-node=${NCPUS_PER_NODE}\" # PE Configuration for gcm_forecast.j\n              setenv    REGRESS_P   \"SBATCH --nodes=${NODES_TWICE} --ntasks-per-node=${NCPUS_PER_NODE_HALF}\" # PE Configuration for gcm_regress.j\n              setenv    POST_Q  \"SBATCH --constraint=${MODEL}\"                                # batch queue name for gcm_post.j\n              setenv    PLOT_Q  \"SBATCH --constraint=${MODEL}\"                                # batch queue name for gcm_plot.j\n              setenv    MOVE_Q  \"SBATCH --partition=datamove\"                                 # batch queue name for gcm_moveplot.j\n              setenv ARCHIVE_Q  \"SBATCH --partition=datamove\"                                 # batch queue name for gcm_archive.j\n              setenv    POST_P  \"SBATCH --nodes=${NPCUS} --ntasks-per-node=${NCPUS_PER_NODE}\" # PE Configuration for gcm_post.j\n              setenv    PLOT_P  \"SBATCH --nodes=4 --ntasks=4\"                                 # PE Configuration for gcm_plot.j\n              setenv ARCHIVE_P  \"SBATCH --ntasks=1\"                                           # PE Configuration for gcm_archive.j\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.4933\nContent: setenv BOUNDARY_DIR \"\"\n\nif( $SITE == 'NAS' ) then\n              setenv BATCH_CMD \"qsub\"                 # PBS Batch command\n              setenv BATCH_GROUP \"PBS -W group_list=\" # PBS Syntax for GROUP\n              setenv BATCH_TIME \"PBS -l walltime=\"    # PBS Syntax for walltime\n              setenv BATCH_JOBNAME \"PBS -N \"          # PBS Syntax for job name\n              setenv BATCH_OUTPUTNAME \"PBS -o \"       # PBS Syntax for job output name\n              setenv BATCH_JOINOUTERR \"PBS -j oe -k oed\"  # PBS Syntax for joining output and error\n              setenv     RUN_FT \"6:00:00\"             # Wallclock Time   for gcm_forecast.j\n              setenv     RUN_T  \"8:00:00\"             # Wallclock Time   for gcm_run.j\n              setenv    POST_T  \"8:00:00\"             # Wallclock Time   for gcm_post.j\n              setenv    PLOT_T  \"8:00:00\"             # Wallclock Time   for gcm_plot.j\n              setenv ARCHIVE_T  \"8:00:00\"             # Wallclock Time   for gcm_archive.j\n              set QTYPE = \"normal\"                    # Queue to use\n\n              @ NPCUS = `echo \"($POST_NPES + $NCPUS_PER_NODE - 1)/$NCPUS_PER_NODE\" | bc`\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.4839\nContent: setenv RUN_Q     \"SBATCH --constraint=${MODEL}\"                              # batch queue name for gcm_run.j\n              setenv RUN_P   \"SBATCH --nodes=${NODES} --ntasks-per-node=${NCPUS_PER_NODE}\" # PE Configuration for gcm_run.j\n              setenv RUN_FP  \"SBATCH --nodes=${NODES} --ntasks-per-node=${NCPUS_PER_NODE}\" # PE Configuration for gcm_forecast.j\n              setenv REGRESS_P   \"SBATCH --nodes=${NODES_TWICE} --ntasks-per-node=${NCPUS_PER_NODE_HALF}\" # PE Configuration for gcm_regress.j\n              setenv POST_Q  NULL                                                          # batch queue name for gcm_post.j\n              setenv PLOT_Q  NULL                                                          # batch queue name for gcm_plot.j\n              setenv MOVE_Q  NULL                                                          # batch queue name for gcm_moveplot.j\n              setenv ARCHIVE_Q  NULL                                                       # batch queue name for gcm_archive.j\n              setenv POST_P  \"SBATCH --ntasks=${POST_NPES}\"                                # PE Configuration for gcm_post.j\n              setenv PLOT_P  \"SBATCH --nodes=4 --ntasks=4\"                                 # PE Configuration for gcm_plot.j\n              setenv ARCHIVE_P  \"SBATCH --ntasks=1\"                                        # PE Configuration for gcm_archive.j\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file5 (gcm_setup.txt)\nRelevance: 0.4595\nContent: setenv     RUN_Q  \"PBS -q ${QTYPE}\"                                                                          # batch queue name for gcm_run.j\n              setenv     RUN_P  \"PBS -l select=${NODES}:ncpus=${NCPUS_PER_NODE}:mpiprocs=${NCPUS_PER_NODE}:model=${MODEL}\" # PE Configuration for gcm_run.j\n              setenv    RUN_FP  \"PBS -l select=24:ncpus=${NCPUS_PER_NODE}:mpiprocs=${NCPUS_PER_NODE}:model=${MODEL}\"       # PE Configuration for gcm_forecast.j\n              setenv REGRESS_P  \"PBS -l select=${NODES_TWICE}:ncpus=${NCPUS_PER_NODE_HALF}:mpiprocs=${NCPUS_PER_NODE_HALF}:model=${MODEL}\" # PE Configuration for gcm_regress.j\n              setenv    POST_Q  \"PBS -q normal\"                                                                            # batch queue name for gcm_post.j\n              setenv    PLOT_Q  \"PBS -q normal\"                                                                            # batch queue name for gcm_plot.j\n              setenv    MOVE_Q  \"PBS -q normal\"                                                                            # batch queue name for gcm_moveplot.j\n              setenv ARCHIVE_Q  \"PBS -q normal\"                                                                            # batch queue name for gcm_archive.j\n              setenv    POST_P  \"PBS -l select=${NPCUS}:ncpus=${NCPUS_PER_NODE}:mpiprocs=${NCPUS_PER_NODE}:model=${MODEL}\" # PE Configuration for gcm_post.j\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.2943\nContent: if( $TOTAL_PES > $NCPUS ) then\n         echo \"CPU Resources are Over-Specified\"\n         echo \"--------------------------------\"\n         echo \"Allotted  NCPUs: $NCPUS\"\n         echo \"Requested NCPUs: $TOTAL_PES\"\n         echo \"\"\n         echo \"Specified NX: $NX\"\n         echo \"Specified NY: $NY\"\n         echo \"\"\n         echo \"Specified model nodes: $NUM_MODEL_NODES\"\n         echo \"Specified oserver nodes: $NUM_OSERVER_NODES\"\n         echo \"Specified cores per node: $NCPUS_PER_NODE\"\n         exit\n      endif\n\n   else\n\n      @ TOTAL_PES = $MODEL_NPES\n\n      if( $TOTAL_PES > $NCPUS ) then\n         echo \"CPU Resources are Over-Specified\"\n         echo \"--------------------------------\"\n         echo \"Allotted  NCPUs: $NCPUS\"\n         echo \"Requested NCPUs: $TOTAL_PES\"\n         echo \"\"\n         echo \"Specified NX: $NX\"\n         echo \"Specified NY: $NY\"\n         echo \"\"\n         echo \"Specified model nodes: $NUM_MODEL_NODES\"\n         echo \"Specified cores per node: $NCPUS_PER_NODE\"\n         exit\n      endif\n\n   endif\n\nelse\n   # This is for the desktop path\n\n   @ TOTAL_PES = $MODEL_NPES\n\nendif\n\n#######################################################################\n#                       GCMEMIP Setup\n#######################################################################\n\nif( $GCMEMIP == TRUE & ! -e $EXPDIR/restarts/$RSTDATE/cap_restart ) then\n\ncd $EXPDIR/restarts/$RSTDATE\n\ncp $HOMDIR/CAP.rc CAP.rc.orig\nawk '{$1=$1};1' < CAP.rc.orig > CAP.rc\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.2897\nContent: # Set OMP_NUM_THREADS\n# -------------------\nsetenv OMP_NUM_THREADS 1\nif ($OMP_NUM_THREADS > 1) then\n  setenv OMP_STACKSIZE 16M\n  setenv KMP_AFFINITY compact\n  echo OMP_STACKSIZE    $OMP_STACKSIZE\n  echo KMP_AFFINITY     $KMP_AFFINITY\n  ./strip GWD_GridComp.rc\n  sed -i -e \"s|FALSE|TRUE|g\" GWD_GridComp.rc\nendif\necho OMP_NUM_THREADS $OMP_NUM_THREADS\n\n# Run GEOSgcm.x\n# -------------\nif( $USE_SHMEM == 1 ) $GEOSBIN/RmShmKeys_sshmpi.csh >& /dev/null\n\nif( $USE_IOSERVER == 1 ) then\n   set IOSERVER_OPTIONS = \"--npes_model $MODEL_NPES --nodes_output_server $NUM_OSERVER_NODES\"\n   set IOSERVER_EXTRA   = \"--oserver_type multigroup --npes_backend_pernode $NUM_BACKEND_PES\"\nelse\n   set IOSERVER_OPTIONS = \"\"\n   set IOSERVER_EXTRA   = \"\"\nendif\n\n{{ SINGULARITY_BUILD }} {{ OCEAN_PRELOAD }} $RUN_CMD $TOTAL_PES $SINGULARITY_RUN $GEOSEXE $IOSERVER_OPTIONS $IOSERVER_EXTRA --logging_config 'logging.yaml'\n{{ NATIVE_BUILD }} {{ OCEAN_PRELOAD }} {{ SEVERAL_TRIES }} $RUN_CMD $TOTAL_PES $GEOSEXE $IOSERVER_OPTIONS $IOSERVER_EXTRA --logging_config 'logging.yaml'\n\nif( $USE_SHMEM == 1 ) $GEOSBIN/RmShmKeys_sshmpi.csh >& /dev/null\n\nif( -e EGRESS ) then\n   set rc = 0\nelse\n   set rc = -1\nendif\necho GEOSgcm Run Status: $rc\n\n# Reset OpenMP Threads to 1\nsetenv OMP_NUM_THREADS 1\n./strip GWD_GridComp.rc\nsed -i -e \"s|TRUE|FALSE|g\" GWD_GridComp.rc\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.2463\nContent: endif # is TSE_TMPDIR defined\n\ncd $SCRDIR\n\n#######################################################################\n#                   Set Experiment Run Parameters\n#######################################################################\n\nset       NX  = `grep '^\\s*NX:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset       NY  = `grep '^\\s*NY:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_IM  = `grep '^\\s*AGCM_IM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_JM  = `grep '^\\s*AGCM_JM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_LM  = `grep '^\\s*AGCM_LM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_IM  = `grep '^\\s*OGCM\\.IM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_JM  = `grep '^\\s*OGCM\\.JM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n{{ COUPLED }} set  OGCM_LM  = `grep '^\\s*OGCM\\.LM:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NX  = `grep '^\\s*OGCM\\.NX:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NY  = `grep '^\\s*OGCM\\.NY:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n\n# Calculate number of cores/nodes for IOSERVER\n# --------------------------------------------\n\nset USE_IOSERVER      = {{ USE_IOSERVER }}\nset NUM_OSERVER_NODES = `grep '^\\s*IOSERVER_NODES:'  $HOMDIR/AGCM.rc | cut -d: -f2`\nset NUM_BACKEND_PES   = `grep '^\\s*NUM_BACKEND_PES:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.2361\nContent: set USE_TSE_TMPDIR = TRUE\n\n   # If we want to use TSE_TMPDIR as the scratch, we create a scratch\n   # directory under TSE_TMPDIR and link it to SCRDIR\n\n   if ( $USE_TSE_TMPDIR == TRUE ) then\n\n      # Finally, we should be careful as there is a possibility we\n      # could collide if two runs use the same TSE_TMPDIR (for example\n      # a packable job). So we use $SLURM_JOB_ID and, if defined,\n      # $SLURM_ARRAY_TASK_ID to create a unique scratch directory\n\n      set TSE_TMPDIR_NAME = $SLURM_JOB_ID\n      if ( $?SLURM_ARRAY_TASK_ID ) then\n         set TSE_TMPDIR_NAME = ${TSE_TMPDIR_NAME}_${SLURM_ARRAY_TASK_ID}\n      endif\n\n      setenv SCRDIR $TSE_TMPDIR/$TSE_TMPDIR_NAME/$SCRDIR_NAME\n\n      if ( -e $EXPDIR/$SCRDIR_NAME || -l $EXPDIR/$SCRDIR_NAME ) /bin/rm -rf $EXPDIR/$SCRDIR_NAME\n      if ( -e $SCRDIR ) /bin/rm -rf $SCRDIR\n      mkdir -p $SCRDIR\n      ln -s $SCRDIR $EXPDIR/$SCRDIR_NAME\n\n   else\n\n      # If USE_TSE_TMPDIR is FALSE, we create a scratch directory\n      # as we did before under the experiment directory\n\n      setenv SCRDIR $EXPDIR/$SCRDIR_NAME\n      if (-e $SCRDIR ) /bin/rm -rf $SCRDIR\n      mkdir -p $SCRDIR\n   endif # USE_TSE_TMPDIR\n\nelse\n\n   # If TSE_TMPDIR is not defined, we are not at NCCS and we have to\n   # act as we did before and create a scratch directory under the\n   # experiment directory\n\n   setenv SCRDIR $EXPDIR/$SCRDIR_NAME\n   if (-e $SCRDIR ) /bin/rm -rf $SCRDIR\n   mkdir -p $SCRDIR\n\nendif # is TSE_TMPDIR defined\n\ncd $SCRDIR\n"}}


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_okPNErEdQnagb1bjrIV9Bw","name":"file_search","args":"{\"query\":\"CICE sea ice model configuration setup\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.4746\nContent: # NOTE: We use a CMake variable here because the shared library\n    # suffix is different on Linux and macOS. This is set by configure_file()\n    if ( $SEAICEMODEL == \"CICE4\" ) then\n       set SEAICE_NAME=\"CICE4\"\n       set SEAICE_PRELOAD = '$GEOSDIR/lib/libCICE4@CMAKE_SHARED_LIBRARY_SUFFIX@'\n       set CICE4=\"\"\n       set CICE6 = \"#DELETE\"\n       set HIST_CICE4 = \"\"\n    else if ( $SEAICEMODEL == \"CICE6\" ) then\n       set SEAICE_NAME=\"CICE6\"\n       set SEAICE_PRELOAD = '$GEOSDIR/lib/libcice6@CMAKE_SHARED_LIBRARY_SUFFIX@'\n       set CICE6=\"\"\n       set CICE4 = \"#DELETE\"\n       set HIST_CICE4 = \"#DELETE\"\n    endif\n\n    if ( $SEAICEMODEL == \"CICE6\" & $OCNMODEL != \"MOM6\" ) then\n       echo\n       echo \"${C1}Ocean Model${CN} must be MOM6 when Seaice Model is CICE6!\"\n       goto OCNMODEL\n    endif\n\n    # combine seaice preload with ocean preload\n    set OCEAN_PRELOAD = `echo ${OCEAN_PRELOAD}`:`echo ${SEAICE_PRELOAD}`\n\n\n    # We only ask this if not MOM6\n    if ( \"$OCNMODEL\" != \"MOM6\" ) then\n       echo \"Enter the Ocean Model ${C1}Vertical Resolution${CN}: ${C2}LM${CN} (Default: 50)\"\n       set   OGCM_LM = $<\n       if( .$OGCM_LM == . ) then\n          set   OGCM_LM = 50\n       endif\n       set OGCM_NX = 36\n       set OGCM_NY = 10\n    endif\n    @   OGCM_NPROCS = $OGCM_NX * $OGCM_NY\n    if ( \"$OCNMODEL\" != \"MIT\" ) then\n       set OGCM_GRID_TYPE = Tripolar\n    endif\n    set LATLON_OGCM = \"\"\n    set CUBE_OGCM = \"#DELETE\"\n    set DATAOCEAN = \"#DELETE\"\n    set OGCM_NF = 1\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.4535\nContent: set IMO = ${OGCM_IM}\n    if( $IMO < 10 ) then\n       set IMO = 000$IMO\n    else if($IMO < 100) then\n       set IMO = 00$IMO\n    else if($IMO < 1000) then\n       set IMO = 0$IMO\n    endif\n\n    set JMO = ${OGCM_JM}\n    if( $JMO < 10 ) then\n       set JMO = 000$JMO\n    else if($JMO < 100) then\n       set JMO = 00$JMO\n    else if($JMO < 1000) then\n       set JMO = 0$JMO\n    endif\n\n    set OCEAN_RES = ${OGRIDTYP}${IMO}x${JMO}\n    set OCEAN_TAG  = Reynolds\n    set SSTNAME  = \"#DELETE\"\n    set SSTFILE  = \"#DELETE\"\n    set ICEFILE  = \"#DELETE\"\n    set KPARFILE = SEAWIFS_KPAR_mon_clim.${OGCM_IM}x${OGCM_JM}\n    set OSTIA    = \"#DELETE\"\n    set OCEANOUT = \"#DELETE\"\n\n    # Seaice Model\n    # -----------\n    SEAICEMODEL:\n    echo \"Choose a ${C1}Seaice Model${CN}: (Default: ${C2}CICE6${CN})\"\n    echo \"   ${C2}CICE4${CN}\"\n    echo \"   ${C2}CICE6${CN}\"\n\n    set SEAICEMODEL  = $<\n    if ( .$SEAICEMODEL == . ) then\n       set SEAICEMODEL  = \"CICE6\"\n    else\n       set SEAICEMODEL = `echo $SEAICEMODEL | tr \"[:lower:]\" \"[:upper:]\"`\n\n       if ( $SEAICEMODEL != \"CICE4\" & $SEAICEMODEL != \"CICE6\" ) then\n          echo\n          echo \"${C1}Seaice Model${CN} must be either CICE4 or CICE6!\"\n          goto SEAICEMODEL\n       else\n          echo\n       endif\n    endif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.4388\nContent: OGCM:\necho \"Do you wish to run the ${C1}COUPLED${CN} Ocean/Sea-Ice Model? (Default: ${C2}NO${CN} or ${C2}FALSE${CN})\"\nset   OGCM  = $<\nif( .$OGCM == . ) then\nset   OGCM  = FALSE\nelse\nset   OGCM  = `echo   $OGCM | tr \"[:lower:]\" \"[:upper:]\"`\nif(  $OGCM == \"Y\"     | \\\n     $OGCM == \"YES\"   | \\\n     $OGCM == \"T\"     | \\\n     $OGCM == \"TRUE\"  ) set OGCM = TRUE\nif(  $OGCM == \"N\"     | \\\n     $OGCM == \"NO\"    | \\\n     $OGCM == \"F\"     | \\\n     $OGCM == \"FALSE\" ) set OGCM = FALSE\n\nif( $OGCM != TRUE & $OGCM != FALSE ) then\necho\necho \"${C1}COUPLED${CN} must be set equal to TRUE or FALSE!\"\ngoto  OGCM\nelse\necho\nendif\nendif\n\nset MPT_SHEPHERD = \"\"\nif( $OGCM == TRUE ) then\n\n    set COUPLED   = \"\"\n    set DATAOCEAN = \"#DELETE\"\n    set OCEAN_NAME = \"\"\n    set OCEAN_PRELOAD = \"\"\n    set SEAICE_NAME = \"\"\n    set SEAICE_PRELOAD = \"\"\n\n    # Ocean Model\n    # -----------\n    OCNMODEL:\n    echo \"Choose an ${C1}Ocean Model${CN}: (Default: ${C2}MOM6${CN})\"\n    echo \"   ${C2}MOM5${CN}\"\n    echo \"   ${C2}MOM6${CN}\"\n    echo \"   ${C2}MIT${CN}\"\n\n    set OCNMODEL  = $<\n    if ( .$OCNMODEL == . ) then\n       set OCNMODEL  = \"MOM6\"\n    else\n       set OCNMODEL = `echo $OCNMODEL | tr \"[:lower:]\" \"[:upper:]\"`\n\n       if ( \"$OCNMODEL\" != \"MOM5\" & \"$OCNMODEL\" != \"MOM6\"  & \"$OCNMODEL\" != \"MIT\") then\n          echo\n          echo \"${C1}Ocean Model${CN} must be either MOM5, MOM6 or MIT!\"\n          goto OCNMODEL\n       else\n          echo\n       endif\n    endif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.3138\nContent: sed -i -e \"s/DT = [0-9]*\\.[0-9]*/DT = $OCEAN_DT/g\" \\\n             -e \"s/DT_THERM = [0-9]*\\.[0-9]*/DT_THERM = $OCEAN_DT/g\" $HOMDIR/MOM_override\n   else if (\"$OCNMODEL\" == \"MOM5\" ) then\n      # With MOM5 we need to change dt lines in input.nml to\n      # use $OCEAN_DT instead. NOTE: This sed assumes integer followed by comma\n\n      sed -i -e \"s/dt_cpld = [0-9]*,/dt_cpld = $OCEAN_DT,/g\" \\\n             -e \"s/dt_atmos = [0-9]*,/dt_atmos = $OCEAN_DT,/g\" $HOMDIR/input.nml\n   endif\n\n   # We also need to change the dt in ice_in as well for CICE6\n   if ( $SEAICE_NAME == \"CICE6\" ) then\n      sed -i -E \"s/^([[:space:]]*dt[[:space:]]*=[[:space:]]*)[0-9]+(\\.[0-9]+)?/\\1${OCEAN_DT}/\" \"$HOMDIR/ice_in\"\n   endif\n\nendif\n\n#######################################################################\n#                       Echo Settings and Messages\n#######################################################################\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.3022\nContent: set OCEAN_TAG = Ostia\n        set SSTNAME  = OSTIA_REYNOLDS\n        set OCEANOUT = \"CS\"\n        set SSTFILE  = dataoceanfile_OSTIA_REYNOLDS_SST.${OGCM_IM}x${OGCM_JM}.\\${YEAR}.data\n        set ICEFILE  = dataoceanfile_OSTIA_REYNOLDS_ICE.${OGCM_IM}x${OGCM_JM}.\\${YEAR}.data\n        set KPARFILE = SEAWIFS_KPAR_mon_clim.${OGCM_IM}x${OGCM_JM}\n        set OGRIDTYP = \"CF\"\n        set OSTIA    = \"\"\n    endif\n\n    set IMO = ${OGCM_IM}\n    set JMO = ${OGCM_JM}\n\n    if( $IMO < 10 ) then\n         set IMO = 000$IMO\n    else if($IMO < 100) then\n         set IMO = 00$IMO\n    else if($IMO < 1000) then\n         set IMO = 0$IMO\n    endif\n\n    if( $JMO < 10 ) then\n         set JMO = 000$JMO\n    else if($JMO < 100) then\n         set JMO = 00$JMO\n    else if($JMO < 1000) then\n         set JMO = 0$JMO\n    endif\n\n    if( $HRCODE == 'cs' ) then\n        set OCEAN_RES =  CF${IMO}x6C\n    else\n        set OCEAN_RES =  DE${IMO}xPE${JMO}\n    endif\n\n    set DATAOCEAN = \"\"\n    set OCEAN_NAME = \"\"\n    set OCEAN_PRELOAD = \"\"\n    set OGCM_LM   =  34\n    set COUPLED   = \"#DELETE\"\n    set MOM5      = \"#DELETE\"\n    set MOM6      = \"#DELETE\"\n    set CICE4     = \"#DELETE\"\n    set CICE6     = \"#DELETE\"\n    set HIST_CICE4 = \"#DELETE\"\n    set OCNMODEL  = \"Data Ocean (${HRCODE})\"\n    set DEFAULT_HISTORY_TEMPLATE=\"HISTORY.AGCM.rc.tmpl\"\n    set MIT       = \"#DELETE\"\n\n    set OGCM_NX       = \"\"\n    set OGCM_NY       = \"\"\n    set OGCM_NPROCS   = \"\"\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file5 (gcm_run.txt)\nRelevance: 0.2966\nContent: {{ COUPLED }} # MOM-Specific Output Files\n{{ COUPLED }} # -------------------------\n{{ MOM5 }} set dsets=\"ocean_month\"\n{{ MOM6 }} set dsets=\"ocean_state prog_z sfc_ave forcing\"\n{{ MOM5 }} foreach dset ( $dsets )\n{{ MOM5 }} set num = `/bin/ls -1 $dset.nc | wc -l`\n{{ MOM5 }} if($num != 0) then\n{{ MOM5 }}    if(! -e $EXPDIR/MOM_Output) mkdir -p $EXPDIR/MOM_Output\n{{ MOM5 }}    /bin/mv $SCRDIR/$dset.nc $EXPDIR/MOM_Output/$dset.${edate}.nc\n{{ MOM5 }} endif\n{{ MOM5 }} end\n{{ MOM6 }} foreach dset ( $dsets )\n{{ MOM6 }} set num = `/bin/ls -1 $dset.nc | wc -l`\n{{ MOM6 }} if($num != 0) then\n{{ MOM6 }}    if(! -e $EXPDIR/MOM_Output) mkdir -p $EXPDIR/MOM_Output\n{{ MOM6 }}    /bin/mv $SCRDIR/$dset.nc $EXPDIR/MOM_Output/$dset.${edate}.nc\n{{ MOM6 }} endif\n{{ MOM6 }} end\n\n{{ CICE6 }} # CICE6-Specific Output Files\n{{ CICE6 }} # -------------------------\n{{ CICE6 }} set dsets=\"iceh\"\n{{ CICE6 }} foreach dset ( $dsets )\n{{ CICE6 }}  set num = `/bin/ls -1 $dset.*.nc | wc -l`\n{{ CICE6 }}  if($num != 0) then\n{{ CICE6 }}     if(! -e $EXPDIR/CICE_Output) mkdir -p $EXPDIR/CICE_Output\n{{ CICE6 }}     /bin/mv $SCRDIR/$dset.*.nc $EXPDIR/CICE_Output/\n{{ CICE6 }}  endif\n{{ CICE6 }} end\n{{ CICE6 }}\n#######################################################################\n#                 Run Post-Processing and Forecasts\n#######################################################################\n\nif ($rc == 0) then\n\n$GEOSUTIL/post/gcmpost.script -source $EXPDIR -movefiles\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.2602\nContent: if (! -e tile.bin) then\n$GEOSBIN/binarytile.x tile.data tile.bin\nendif\n\n# If running in dual ocean mode, link sst and fraci data here\n#set yy  = `cat cap_restart | cut -c1-4`\n#echo $yy\n#ln -sf $SSTDIR/dataoceanfile_MERRA2_SST.${OGCM_IM}x${OGCM_JM}.${yy}.data sst.data\n#ln -sf $SSTDIR/dataoceanfile_MERRA2_ICE.${OGCM_IM}x${OGCM_JM}.${yy}.data fraci.data\n\n{{ CICE6 }} #detect exisistence of certain fields in CICE6 restart\n{{ CICE6 }} ncdump -h INPUT/iced.nc | grep 'apnd' > /dev/null\n{{ CICE6 }} if( $status == 0 ) then\n{{ CICE6 }}    echo 'pond state in restart, turn on restart flag if not already'\n{{ CICE6 }}    sed -i -E 's/^[[:space:]]*restart_pond_lvl[[:space:]]*=[[:space:]]*\\.false\\./    restart_pond_lvl  = .true./' ice_in\n{{ CICE6 }} else\n{{ CICE6 }}    echo 'pond state NOT in restart, turn off restart flag if already on'\n{{ CICE6 }}    sed -i -E 's/^[[:space:]]*restart_pond_lvl[[:space:]]*=[[:space:]]*\\.true\\./    restart_pond_lvl  = .false./' ice_in\n{{ CICE6 }} endif\n\n#######################################################################\n#                Split Saltwater Restart if detected\n#######################################################################\n\nif ( (-e $SCRDIR/openwater_internal_rst) && (-e $SCRDIR/seaicethermo_internal_rst)) then\n  echo \"Saltwater internal state is already split, good to go!\"\nelse\n if ( ( ( -e $SCRDIR/saltwater_internal_rst ) || ( -e $EXPDIR/saltwater_internal_rst) ) && ( $counter == 1 ) ) then\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.2328\nContent: endif # is TSE_TMPDIR defined\n\ncd $SCRDIR\n\n#######################################################################\n#                   Set Experiment Run Parameters\n#######################################################################\n\nset       NX  = `grep '^\\s*NX:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset       NY  = `grep '^\\s*NY:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_IM  = `grep '^\\s*AGCM_IM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_JM  = `grep '^\\s*AGCM_JM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_LM  = `grep '^\\s*AGCM_LM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_IM  = `grep '^\\s*OGCM\\.IM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_JM  = `grep '^\\s*OGCM\\.JM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n{{ COUPLED }} set  OGCM_LM  = `grep '^\\s*OGCM\\.LM:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NX  = `grep '^\\s*OGCM\\.NX:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NY  = `grep '^\\s*OGCM\\.NY:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n\n# Calculate number of cores/nodes for IOSERVER\n# --------------------------------------------\n\nset USE_IOSERVER      = {{ USE_IOSERVER }}\nset NUM_OSERVER_NODES = `grep '^\\s*IOSERVER_NODES:'  $HOMDIR/AGCM.rc | cut -d: -f2`\nset NUM_BACKEND_PES   = `grep '^\\s*NUM_BACKEND_PES:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.2314\nContent: /bin/mv ww3_multi.nml ww3_multi.nml.tmp\n    cat ww3_multi.nml.tmp | sed -e \"s?$oldstring?$newstring?g\" > ww3_multi.nml\n    /bin/rm ww3_multi.nml.tmp\n\n    # set end date\n    set oldstring =  `grep '^\\s*DOMAIN%STOP' ww3_multi.nml`\n    set newstring =  \"DOMAIN%STOP = '${nymde} ${nhmse}'\"\n\n    /bin/mv ww3_multi.nml ww3_multi.nml.tmp\n    cat ww3_multi.nml.tmp | sed -e \"s?$oldstring?$newstring?g\" > ww3_multi.nml\n    /bin/rm ww3_multi.nml.tmp\nendif\n\n{{ COUPLED }}# gcm_setup will make sure AGCM.rc, MOM_override and CICE6 use a Ocean DT\n{{ COUPLED }}# consistent with CAP.rc HEARTBEAT_DT. But a user might change the\n{{ COUPLED }}# HEARTBEAT_DT in CAP.rc at run time, so we need to update the dt in\n{{ COUPLED }}# the other files\n\n{{ COUPLED }}set HEARTBEAT_DT = `grep '^\\s*HEARTBEAT_DT:' CAP.rc | cut -d: -f2 | awk '{print $1}'`\n\n{{ COUPLED }} sed -i -e \"s/OGCM_RUN_DT: [0-9]\\+\\(\\.[0-9]\\+\\)\\?/OGCM_RUN_DT: $HEARTBEAT_DT/g\" AGCM.rc\n{{ MOM5 }} sed -i -e \"s/dt_cpld = [0-9]\\+\\(\\.[0-9]\\+\\)\\?,/dt_cpld = $HEARTBEAT_DT,/g\" \\\n{{ MOM5 }}        -e \"s/dt_atmos = [0-9]\\+\\(\\.[0-9]\\+\\)\\?,/dt_atmos = $HEARTBEAT_DT,/g\" MOM_override\n{{ MOM6 }} sed -i -e \"s/DT = [0-9]\\+\\(\\.[0-9]\\+\\)\\?/DT = $HEARTBEAT_DT/g\" \\\n{{ MOM6 }}        -e \"s/DT_THERM = [0-9]\\+\\(\\.[0-9]\\+\\)\\?/DT_THERM = $HEARTBEAT_DT/g\" MOM_override\n{{ CICE6 }} sed -i -E \"s/^([[:space:]]*dt[[:space:]]*=[[:space:]]*)[0-9]+(\\.[0-9]+)?/\\1${HEARTBEAT_DT}/\" ice_in\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.2217\nContent: {{ MIT }} if (! -e mitocean_run) mkdir -p mitocean_run\n{{ MIT }} cd mitocean_run\n{{ MIT }}\n{{ MIT }} # link mit configuration and initialization files\n{{ MIT }} ln -sf $EXPDIR/mit_input/* .\n{{ MIT }} # link mitgcm restarts if exist\n{{ MIT }} /bin/ln -sf $EXPDIR/restarts/pic* .\n{{ MIT }} # make an archive folder for mitgcm run\n{{ MIT }} mkdir $EXPDIR/mit_output\n{{ MIT }}\n{{ MIT }} # Calculate segment time steps\n{{ MIT }} set mit_nTimeSteps = `cat ${SCRDIR}/AGCM.rc | grep OGCM_RUN_DT: | cut -d: -f2 | tr -s \" \" | cut -d\" \" -f2`\n{{ MIT }} @ mit_nTimeSteps = ${mitdt} / $mit_nTimeSteps\n{{ MIT }}\n{{ MIT }} #change namelist variables in data - nTimeSteps, chkptFreq and monitorFreq\n{{ MIT }} sed -i \"s/nTimeSteps.*/nTimeSteps       = ${mit_nTimeSteps},/\" data\n{{ MIT }} sed -i \"s/chkptFreq.*/chkptFreq        = ${mitdt}.0,/\" data\n{{ MIT }} sed -i \"s/pChkptFreq.*/pChkptFreq        = ${mitdt}.0,/\" data\n{{ MIT }} # get nIter0\n{{ MIT }}\n{{ MIT }} if (! -e ${EXPDIR}/restarts/MITgcm_restart_dates.txt ) then\n{{ MIT }}   set nIter0 = `grep nIter0 data | tr -s \" \" | cut -d\"=\" -f2 | cut -d\",\" -f1 | awk '{$1=$1;print}'`\n{{ MIT }} else\n{{ MIT }}   set nIter0 = `grep \"$nymdc $nhmsc\" ${EXPDIR}/restarts/MITgcm_restart_dates.txt | cut -d\" \" -f5`\n{{ MIT }}   if ( $nIter0 == \"\" ) then\n{{ MIT }}     echo \"No ocean restart file for $nymdc $nhmsc, exiting\"\n{{ MIT }}     echo \"If this is a new initialized experiment, delete:\"\n{{ MIT }}     echo \"${EXPDIR}/restarts/MITgcm_restart_dates.txt\"\n"}}


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_VWyeZuGJS-ejNlIbr5DinA","name":"file_search","args":"{\"query\":\"template substitution sed sedfile variable replacement\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.3021\nContent: s?{{ GCMVER }}?$GCMVER?g\ns?{{ EXPSRC }}?$GEOSTAG?g\ns?{{ EXPID }}?$EXPID?g\ns?{{ RUN_N }}?$RUN_N?g\ns?{{ RUN_FN }}?$RUN_FN?g\ns?{{ RUN_FT }}?$RUN_FT?g\ns?{{ RUN_T }}?$RUN_T?g\ns?{{ RUN_P }}?$RUN_P?g\ns?{{ RUN_FP }}?$RUN_FP?g\ns?{{ RUN_Q }}?$RUN_Q?g\ns?{{ REGRESS_P }}?$REGRESS_P?g\ns?{{ POST_N }}?$POST_N?g\ns?{{ POST_T }}?$POST_T?g\ns?{{ POST_P }}?$POST_P?g\ns?{{ POST_Q }}?$POST_Q?g\ns?{{ MOVE_N }}?$MOVE_N?g\ns?{{ PLOT_N }}?$PLOT_N?g\ns?{{ PLOT_T }}?$PLOT_T?g\ns?{{ PLOT_P }}?$PLOT_P?g\ns?{{ PLOT_Q }}?$PLOT_Q?g\ns?{{ MOVE_Q }}?$MOVE_Q?g\ns?{{ MOVE_P }}?$MOVE_P?g\ns?{{ ARCHIVE_N }}?$ARCHIVE_N?g\ns?{{ ARCHIVE_T }}?$ARCHIVE_T?g\ns?{{ ARCHIVE_P }}?$ARCHIVE_P?g\ns?{{ ARCHIVE_Q }}?$ARCHIVE_Q?g\ns?{{ REGRESS_N }}?$REGRESS_N?g\ns?{{ BCSDIR }}?$BCSDIR?g\ns?{{ SSTDIR }}?$SSTDIR?g\ns?{{ SSTNAME }}?$SSTNAME?g\ns?{{ OCEANOUT }}?$OCEANOUT?g\ns?{{ LSMBCS }}?$LSM_BCS?g\ns?{{ EMIP_BCS_IN }}?$EMIP_BCS_IN?g\ns?{{ EMIP_MERRA2 }}?$EMIP_MERRA2?g\ns?{{ BCSTAG }}?$OCEAN_TAG?g\ns?{{ SSTFILE }}?$SSTFILE?g\ns?{{ ICEFILE }}?$ICEFILE?g\ns?{{ KPARFILE }}?$KPARFILE?g\ns?{{ CHMDIR }}?$CHMDIR?g\ns?{{ COUPLEDIR }}?$COUPLEDIR?g\ns?{{ GWDRSDIR }}?$GWDRSDIR?g\ns?{{ NCAR_NRDG }}?$NCAR_NRDG?g\ns?{{ EXPDIR }}?$EXPDIR?g\ns?{{ EXPDSC }}?$EXPDSC?g\ns?{{ HOMDIR }}?$HOMDIR?g\ns?{{ BATCH_GROUP }}?${BATCH_GROUP}${GROUP}?g\ns?{{ BATCH_TIME }}?$BATCH_TIME?g\ns?{{ BATCH_CMD }}?$BATCH_CMD?g\ns?{{ BATCH_JOBNAME }}?$BATCH_JOBNAME?g\ns?{{ BATCH_OUTPUTNAME }}?$BATCH_OUTPUTNAME?g\ns?{{ BATCH_JOINOUTERR }}?$BATCH_JOINOUTERR?g\ns?{{ SITE }}?$SITE?g\ns?{{ GEOSDIR }}?$GEOSDIR?g\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.2973\nContent: s/{{ INTERPOLATE_SST }}/$INTERPOLATE_SST/g\ns/{{ HIST_IM }}/$HIST_IM/g\ns/{{ HIST_JM }}/$HIST_JM/g\ns/{{ CLIM_IM }}/$CLIM_IM/g\ns/{{ CLIM_JM }}/$CLIM_JM/g\n\ns/{{ ISCCP_SATSIM }}/1/g\ns/{{ MODIS_SATSIM }}/0/g\ns/{{ RADAR_SATSIM }}/0/g\ns/{{ LIDAR_SATSIM }}/0/g\ns/{{ MISR_SATSIM }}/0/g\ns/{{ SATSIM }}/0/g\n\ns/{{ USE_SKIN_LAYER }}/1/g\ns/{{ ANALYZE_TS }}/0/g\n\ns/{{ LSM_CHOICE }}/$LSM_CHOICE/g\n\ns/{{ MP_TURN_OFF_WSUB_EXTDATA }}/$MP_TURN_OFF_WSUB_EXTDATA/g\n\ns?{{ BACM_1M_ }}?$BACM_1M_?g\ns?{{ GFDL_1M_ }}?$GFDL_1M_?g\ns?{{ MGB2_2M_ }}?$MGB2_2M_?g\n\ns?{{ PRELOAD_COMMAND }}?$PRELOAD_COMMAND?g\ns?{{ LD_LIBRARY_PATH_CMD }}?$LD_LIBRARY_PATH_CMD?g\ns?{{'{'}}{{LD_LIBRARY_PATH_CMD}}{{'}'}}?\\{$LD_LIBRARY_PATH_CMD\\}?g\ns?{{ RUN_CMD }}?$RUN_CMD?g\n\ns?{{ MODELATM }}?$MODELATM?g\ns?{{ USE_DATA_ATM4OCN }}?$USE_DATA_ATM4OCN?g\n\nEOF\n\n# Added FV3/GFDL-MP Specific Parameters\n# -------------------------------------\n\ncat >> $HOMDIR/sedfile << EOF\n\ns?{{ FV_SCHMIDT }}?$SCHMIDT?g\ns?{{ FV_STRETCH_FAC }}?$STRETCH_FAC?g\ns?{{ FV_TARGET_LON }}?$TARGET_LON?g\ns?{{ FV_TARGET_LAT }}?$TARGET_LAT?g\n\nEOF\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.2628\nContent: s?{{ OGCM_IS_FCST }}?$OGCM_IS_FCST?g\ns^{{ BOOT }}^YES^g\ns^{{ BCSRES }}^$BCSRES^g\ns^{{ OCEANtag }}^$OCEAN_RES^g\ns^{{ ATMOStag }}^$ATMOS_RES^g\ns^{{ RES_DATELINE }}^$RES_DATELINE^g\ns^{{ TILEDATA }}^$TILEDATA^g\ns^{{ TILEBIN }}^$TILEBIN^g\ns/{{ DT }}/$DT/g\ns/{{ CONV_DT }}/$CONV_DT/g\ns/{{ CHEM_DT }}/$CHEM_DT/g\ns/{{ SOLAR_DT }}/$SOLAR_DT/g\ns/{{ IRRAD_DT }}/$IRRAD_DT/g\ns/{{ OCEAN_DT }}/$OCEAN_DT/g\ns/{{ NX }}/$NX/g\ns/{{ NY }}/$NY/g\ns/{{ USE_SHMEM }}/$USE_SHMEM/g\ns/{{ USE_IOSERVER }}/$USE_IOSERVER/g\ns/{{ NUM_OSERVER_NODES }}/$NUM_OSERVER_NODES/g\ns/{{ NUM_BACKEND_PES }}/$NUM_BACKEND_PES/g\ns/{{ RESTART_BY_OSERVER }}/$RESTART_BY_OSERVER/g\ns#{{ SEVERAL_TRIES }}#$SEVERAL_TRIES#g\ns/{{ NCPUS_PER_NODE }}/$NCPUS_PER_NODE/g\ns/{{ NUM_READERS }}/$NUM_READERS/g\ns/{{ NUM_WRITERS }}/$NUM_WRITERS/g\ns/{{ LATLON_AGCM }}/$LATLON_AGCM/g\ns?{{ LATLON_OGCM }}?$LATLON_OGCM?g\ns/{{ CUBE_AGCM }}/$CUBE_AGCM/g\ns?{{ CUBE_OGCM }}?$CUBE_OGCM?g\ns/{{ GRID_TYPE }}/$GRID_TYPE/g\ns/{{ AGCM_NF }}/$AGCM_NF/g\ns/{{ AGCM_IM }}/$AGCM_IM/g\ns/{{ AGCM_JM }}/$AGCM_JM/g\ns/{{ AGCM_LM }}/$AGCM_LM/g\ns/{{ OGCM_IM }}/$OGCM_IM/g\ns/{{ OGCM_JM }}/$OGCM_JM/g\ns/{{ OGCM_LM }}/$OGCM_LM/g\ns/{{ OGCM_NF }}/$OGCM_NF/g\ns/{{ OGCM_GRID_TYPE }}/$OGCM_GRID_TYPE/g\ns/{{ BEG_DATE }}/${BEG_DATE}/g\ns/{{ END_DATE }}/${END_DATE}/g\ns/{{ JOB_SGMT }}/${JOB_SGMT}/g\ns/{{ NUM_SGMT }}/${NUM_SGMT}/g\n\ns/{{ CONUS }}/${CONUS}/g\ns/{{ CONVPAR_OPTION }}/${CONVPAR_OPTION}/g\ns/{{ STRETCH_FACTOR }}/${STRETCH_FACTOR}/g\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.2273\nContent: set TMPHIST = `mktemp`\n\n  # Check to see if the HISTORY template exists in the $ETCDIR\n  if( -f $ETCDIR/$HISTORY_TEMPLATE ) then\n     set check = TRUE\n     /bin/cp -f $ETCDIR/$HISTORY_TEMPLATE $TMPHIST\n  # else check if the file exists (assuming they sent in full path)\n  else if( -e $HISTORY_TEMPLATE ) then\n     set check = TRUE\n     /bin/cp -f $HISTORY_TEMPLATE $TMPHIST\n  else\n     echo \"Error: Could not find ${RED}${HISTORY_TEMPLATE}${RESET}\"\n     echo \"\"\n     set check = FALSE\n  endif\nend\n\necho \"\"\necho \"Using ${C2}${HISTORY_TEMPLATE}${CN}\"\n\n#######################################################################\n#                  Architecture Specific Variables\n#######################################################################\n\n@ MODEL_NPES = $NX * $NY\n\n# Calculate OSERVER nodes based on recommended algorithm\nif ( $DO_IOS == TRUE ) then\n\n   # In the calculations below, the weird bc-awk command is to round up the floating point calcs\n\n   # First we calculate the number of model nodes\n   set NUM_MODEL_NODES=`echo \"scale=6;($MODEL_NPES / $NCPUS_PER_NODE)\" | bc | awk 'function ceil(x, y){y=int(x); return(x>y?y+1:y)} {print ceil($1)}'`\n\n   # Next the number of frontend PEs is 10% of the model PEs\n   set NUM_FRONTEND_PES=`echo \"scale=6;($MODEL_NPES * 0.1)\" | bc | awk 'function ceil(x, y){y=int(x); return(x>y?y+1:y)} {print ceil($1)}'`\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.2120\nContent: echo \"$NEWHOMDIR\" >> $NEWEXPDIR/.HOMDIR\n/bin/cp $OLDEXPDIR/GEOSgcm.x $NEWEXPDIR\n/bin/cp -a $OLDEXPDIR/RC $NEWEXPDIR/RC\n\n# -----------------------------------------------------\n# Now actually change the various environment variables\n# -----------------------------------------------------\n\ncat > $SEDFILE << EOF\n/^setenv \\+EXPDIR/ s#$OLDEXPDIR#$NEWEXPDIR#\n/^setenv \\+HOMDIR/ s#$OLDHOMDIR#$NEWHOMDIR#\n/^setenv \\+EXPID/  s#$OLDEXPID#$NEWEXPID#\n/^set \\+EXPDIR/ s#$OLDEXPDIR#$NEWEXPDIR#\n/^set \\+HOMDIR/ s#$OLDHOMDIR#$NEWHOMDIR#\n/^set \\+EXPID/  s#$OLDEXPID#$NEWEXPID#\n/^EXPID:/  s#$OLDEXPID#$NEWEXPID#\n/GEOSUTIL\\/post\\/gcmpost.script/ s#$OLDEXPDIR#$NEWEXPDIR#\n/group_list/ s#\\(group_list=\\)\\(.*\\)#\\1$GROUProot#\n/^#SBATCH -A/ s#\\(SBATCH -A \\)\\(.*\\)#\\1$GROUProot#\n/^#SBATCH --account=/ s#\\(SBATCH --account=\\)\\(.*\\)#\\1$GROUProot#\nEOF\n\nforeach file (`cat $NEWEXPFILES`)\n   sed -i -f $SEDFILE $file\nend\n\n# ------------------------------------------\n# Change the EXPDSC in HISTORY.rc to reflect\n# the fact this experiment was cloned\n# ------------------------------------------\n\n#sed -i -e \"/^EXPDSC:/ s#\\(EXPDSC: \\)\\(.*\\)#\\1${NEWEXPID}_clonedfrom_${OLDEXPID}_by_${OLDUSER}#\" $NEWHOMDIR/HISTORY.rc\n sed -i -e \"/^EXPDSC:/ s#\\(EXPDSC: \\)\\(.*\\)#\\1${EXPDSC}#\" $NEWHOMDIR/HISTORY.rc\n sed -i -e \"/^EXPID:/ s#\\(EXPID: \\)\\(.*\\)#\\1${NEWEXPID}#\" $NEWHOMDIR/HISTORY.rc\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file5 (gcm_run.txt)\nRelevance: 0.1947\nContent: if( $AGCM_LM  != 72 ) then\n    set files = `/bin/ls  *.yaml`\n    foreach file ($files)\n      cp $file dummy\n      cat dummy | sed -e \"s|/L72/|/L${AGCM_LM}/|g\" | sed -e \"s|z72|z${AGCM_LM}|g\" > $file\n    end\n\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.1792\nContent: # Modify GAAS_GridComp_ExtData and Link REPLAY files\n     # ---------------------------------------------\n     /bin/mv -f GAAS_GridComp_ExtData.yaml GAAS_GridComp_ExtData.yaml.tmpl\n     cat GAAS_GridComp_ExtData.yaml.tmpl | sed -e \"s?das.aod_?chem/Y%y4/M%m2/${ANA_EXPID}.aod_?g\" > GAAS_GridComp_ExtData.yaml\n\n     /bin/mv -f GAAS_GridComp_ExtData.rc GAAS_GridComp_ExtData.rc.tmpl\n     cat GAAS_GridComp_ExtData.rc.tmpl | sed -e \"s?das.aod_?chem/Y%y4/M%m2/${ANA_EXPID}.aod_?g\" > GAAS_GridComp_ExtData.rc\n\n     /bin/ln -sf ${ANA_LOCATION}/chem .\n     /bin/ln -sf ${ANA_LOCATION}/${REPLAY_FILE_TYPE} .\n     /bin/ln -sf ${ANA_LOCATION}/${REPLAY_FILE09_TYPE} .\n\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.1787\nContent: /bin/mv CAP.rc CAP.rc.orig\nawk '{$1=$1};1' < CAP.rc.orig > CAP.rc\n\n# Set Time Variables for Current_(c), Ending_(e), and Segment_(s) dates\n# ---------------------------------------------------------------------\nset nymdc = `awk '{print $1}' cap_restart`\nset nhmsc = `awk '{print $2}' cap_restart`\nset nymde = `grep '^\\s*END_DATE:' CAP.rc | cut -d: -f2 | awk '{print $1}'`\nset nhmse = `grep '^\\s*END_DATE:' CAP.rc | cut -d: -f2 | awk '{print $2}'`\nset nymds = `grep '^\\s*JOB_SGMT:' CAP.rc | cut -d: -f2 | awk '{print $1}'`\nset nhmss = `grep '^\\s*JOB_SGMT:' CAP.rc | cut -d: -f2 | awk '{print $2}'`\n\n# Compute Time Variables at the Finish_(f) of current segment\n# -----------------------------------------------------------\nset nyear   = `echo $nymds | cut -c1-4`\nset nmonth  = `echo $nymds | cut -c5-6`\nset nday    = `echo $nymds | cut -c7-8`\nset nhour   = `echo $nhmss | cut -c1-2`\nset nminute = `echo $nhmss | cut -c3-4`\nset nsec    = `echo $nhmss | cut -c5-6`\n       @ dt = $nsec + 60 * $nminute + 3600 * $nhour + 86400 * $nday\n\nset nymdf = $nymdc\nset nhmsf = $nhmsc\nset date  = `$GEOSBIN/tick $nymdf $nhmsf $dt`\nset nymdf =  $date[1]\nset nhmsf =  $date[2]\nset year  = `echo $nymdf | cut -c1-4`\nset month = `echo $nymdf | cut -c5-6`\nset day   = `echo $nymdf | cut -c7-8`\n\n     @  month = $month + $nmonth\nwhile( $month > 12 )\n     @  month = $month - 12\n     @  year  = $year  + 1\nend\n     @  year  = $year  + $nyear\n     @ nymdf  = $year * 10000 + $month * 100 + $day\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.1664\nContent: {{ SINGULARITY_BUILD }}       echo \"\"\n{{ SINGULARITY_BUILD }}       echo \"      So, we will *ignore* the local GEOSgcm.x and \"\n{{ SINGULARITY_BUILD }}       echo \"      instead use $GEOSBIN/GEOSgcm.x\"\n{{ SINGULARITY_BUILD }}       echo \"\"\n{{ SINGULARITY_BUILD }}    else\n{{ SINGULARITY_BUILD }}       echo \"Using GEOSgcm.x from $GEOSBIN\"\n{{ SINGULARITY_BUILD }}    endif\n{{ SINGULARITY_BUILD }}    setenv GEOSEXE $GEOSBIN/GEOSgcm.x\n{{ SINGULARITY_BUILD }} else\n{{ SINGULARITY_BUILD }}    echo \"Using GEOSgcm.x from $GEOSBIN\"\n{{ SINGULARITY_BUILD }}    setenv GEOSEXE $GEOSBIN/GEOSgcm.x\n{{ SINGULARITY_BUILD }} endif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.1517\nContent: /bin/mv ww3_multi.nml ww3_multi.nml.tmp\n    cat ww3_multi.nml.tmp | sed -e \"s?$oldstring?$newstring?g\" > ww3_multi.nml\n    /bin/rm ww3_multi.nml.tmp\n\n    # set end date\n    set oldstring =  `grep '^\\s*DOMAIN%STOP' ww3_multi.nml`\n    set newstring =  \"DOMAIN%STOP = '${nymde} ${nhmse}'\"\n\n    /bin/mv ww3_multi.nml ww3_multi.nml.tmp\n    cat ww3_multi.nml.tmp | sed -e \"s?$oldstring?$newstring?g\" > ww3_multi.nml\n    /bin/rm ww3_multi.nml.tmp\nendif\n\n{{ COUPLED }}# gcm_setup will make sure AGCM.rc, MOM_override and CICE6 use a Ocean DT\n{{ COUPLED }}# consistent with CAP.rc HEARTBEAT_DT. But a user might change the\n{{ COUPLED }}# HEARTBEAT_DT in CAP.rc at run time, so we need to update the dt in\n{{ COUPLED }}# the other files\n\n{{ COUPLED }}set HEARTBEAT_DT = `grep '^\\s*HEARTBEAT_DT:' CAP.rc | cut -d: -f2 | awk '{print $1}'`\n\n{{ COUPLED }} sed -i -e \"s/OGCM_RUN_DT: [0-9]\\+\\(\\.[0-9]\\+\\)\\?/OGCM_RUN_DT: $HEARTBEAT_DT/g\" AGCM.rc\n{{ MOM5 }} sed -i -e \"s/dt_cpld = [0-9]\\+\\(\\.[0-9]\\+\\)\\?,/dt_cpld = $HEARTBEAT_DT,/g\" \\\n{{ MOM5 }}        -e \"s/dt_atmos = [0-9]\\+\\(\\.[0-9]\\+\\)\\?,/dt_atmos = $HEARTBEAT_DT,/g\" MOM_override\n{{ MOM6 }} sed -i -e \"s/DT = [0-9]\\+\\(\\.[0-9]\\+\\)\\?/DT = $HEARTBEAT_DT/g\" \\\n{{ MOM6 }}        -e \"s/DT_THERM = [0-9]\\+\\(\\.[0-9]\\+\\)\\?/DT_THERM = $HEARTBEAT_DT/g\" MOM_override\n{{ CICE6 }} sed -i -E \"s/^([[:space:]]*dt[[:space:]]*=[[:space:]]*)[0-9]+(\\.[0-9]+)?/\\1${HEARTBEAT_DT}/\" ice_in\n"}}


**ChatGSFC**
No, let me continue. I need a bit more time to complete the full analysis and mapping. Let me extract more details and create the comprehensive mapping to our modern architecture.


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_Cyi6V7aNRbiUdx1_dWOoag","name":"file_search","args":"{\"query\":\"clone experiment copy existing configuration OLDEXPID OLDEXPDIR\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.6216\nContent: if ( -e $NEWEXPDIR/plot/gcm_moveplot.j ) then\n   sed -i -e \"/^#PBS -N/ s#\\(PBS -N \\)\\(.*\\)#\\1$MOVE_N#\"    \\\n          -e \"/^#SBATCH --job-name=/ s#\\(SBATCH --job-name=\\)\\(.*\\)#\\1$MOVE_N#\" $NEWEXPDIR/plot/gcm_moveplot.j\nendif\n\nsed -i -e \"/^#PBS -N/ s#\\(PBS -N \\)\\(.*\\)#\\1$ARCHIVE_N#\" \\\n       -e \"/^#SBATCH --job-name=/ s#\\(SBATCH --job-name=\\)\\(.*\\)#\\1$ARCHIVE_N#\" $NEWEXPDIR/archive/gcm_archive.j\nsed -i -e \"/^#PBS -N/ s#\\(PBS -N \\)\\(.*\\)#\\1$REGRESS_N#\" \\\n       -e \"/^#SBATCH --job-name=/ s#\\(SBATCH --job-name=\\)\\(.*\\)#\\1$REGRESS_N#\" $NEWEXPDIR/regress/gcm_regress.j\n\n# --------------------------\n# Echo Settings and Messages\n# --------------------------\n\necho \"Done with cloning!\"\necho \"------------------\"\necho \" \"\necho \"Original Experiment Directory: ${C2}${OLDEXPDIR}${CN}\"\necho \"------------------------------\"\necho \" \"\necho \"You must now copy your ${C1}Initial Conditions${CN} into: \"\necho \"----------------------------------------------- \"\necho \"${C2}${NEWEXPDIR}${CN}\"\necho \"\"\necho \"\"\n\n# -------------------------\n# Clean up the mktemp files\n# -------------------------\n\n/bin/rm $FILES_TO_PROCESS\n/bin/rm $OLDEXPFILES\n/bin/rm $NEWEXPFILES\n/bin/rm $COPYSCRIPT\n/bin/rm $SEDFILE\n# TMPHIST and TMPOCEANDIR are not defined if cloning\nif ( $KLONE == \"FALSE\" ) then\n   /bin/rm -f $TMPHIST\n   /bin/rm -rf $TMPOCEANDIR\nendif\n\n# ------------------------\n# Cloned Experiment Source\n# ------------------------\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.5666\nContent: # Check for CLONE\n# ---------------\nASKCLONE:\necho \"Do you wish to ${C1}CLONE${CN} an old experiment? (Default: ${C2}NO${CN} or ${C2}FALSE${CN})\"\nset   KLONE  = $<\nif( .$KLONE == . ) then\n   set   KLONE  = FALSE\nelse\n   set   KLONE  = `echo   $KLONE | tr \"[:lower:]\" \"[:upper:]\"`\n   if(  $KLONE == \"Y\"     | \\\n        $KLONE == \"YES\"   | \\\n        $KLONE == \"T\"     | \\\n        $KLONE == \"TRUE\"  ) set KLONE = TRUE\n   if(  $KLONE == \"N\"     | \\\n        $KLONE == \"NO\"    | \\\n        $KLONE == \"F\"     | \\\n        $KLONE == \"FALSE\" ) set KLONE = FALSE\n\n   if( $KLONE != \"TRUE\" & $KLONE != \"FALSE\" ) then\n      echo\n      echo \"${C1}CLONE${CN} must be set equal to ${C2}TRUE${CN} or ${C2}FALSE${CN}!\"\n      goto ASKCLONE\n   else if ( $KLONE == \"TRUE\" ) then\n      goto DOCLONE\n   endif\nendif\n\n#######################################################################\n#          Continue to enter in experiment parameters\n#######################################################################\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.5584\nContent: echo \"$NEWHOMDIR\" >> $NEWEXPDIR/.HOMDIR\n/bin/cp $OLDEXPDIR/GEOSgcm.x $NEWEXPDIR\n/bin/cp -a $OLDEXPDIR/RC $NEWEXPDIR/RC\n\n# -----------------------------------------------------\n# Now actually change the various environment variables\n# -----------------------------------------------------\n\ncat > $SEDFILE << EOF\n/^setenv \\+EXPDIR/ s#$OLDEXPDIR#$NEWEXPDIR#\n/^setenv \\+HOMDIR/ s#$OLDHOMDIR#$NEWHOMDIR#\n/^setenv \\+EXPID/  s#$OLDEXPID#$NEWEXPID#\n/^set \\+EXPDIR/ s#$OLDEXPDIR#$NEWEXPDIR#\n/^set \\+HOMDIR/ s#$OLDHOMDIR#$NEWHOMDIR#\n/^set \\+EXPID/  s#$OLDEXPID#$NEWEXPID#\n/^EXPID:/  s#$OLDEXPID#$NEWEXPID#\n/GEOSUTIL\\/post\\/gcmpost.script/ s#$OLDEXPDIR#$NEWEXPDIR#\n/group_list/ s#\\(group_list=\\)\\(.*\\)#\\1$GROUProot#\n/^#SBATCH -A/ s#\\(SBATCH -A \\)\\(.*\\)#\\1$GROUProot#\n/^#SBATCH --account=/ s#\\(SBATCH --account=\\)\\(.*\\)#\\1$GROUProot#\nEOF\n\nforeach file (`cat $NEWEXPFILES`)\n   sed -i -f $SEDFILE $file\nend\n\n# ------------------------------------------\n# Change the EXPDSC in HISTORY.rc to reflect\n# the fact this experiment was cloned\n# ------------------------------------------\n\n#sed -i -e \"/^EXPDSC:/ s#\\(EXPDSC: \\)\\(.*\\)#\\1${NEWEXPID}_clonedfrom_${OLDEXPID}_by_${OLDUSER}#\" $NEWHOMDIR/HISTORY.rc\n sed -i -e \"/^EXPDSC:/ s#\\(EXPDSC: \\)\\(.*\\)#\\1${EXPDSC}#\" $NEWHOMDIR/HISTORY.rc\n sed -i -e \"/^EXPID:/ s#\\(EXPID: \\)\\(.*\\)#\\1${NEWEXPID}#\" $NEWHOMDIR/HISTORY.rc\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.5013\nContent: # ------------------------------------------------------\n# To setup the clone, we need to look in a couple files,\n# so make sure they are readable\n# ------------------------------------------------------\n\nif ( ! -r $CLONEDIR/gcm_run.j ) then\n   echo\n   echo \"$CLONEDIR/gcm_run.j is not readable. Please check permissions.\"\n   exit 1\nendif\n\nif ( ! -r $CLONEDIR/HISTORY.rc ) then\n   echo\n   echo \"$CLONEDIR/HISTORY.rc is not readable. Please check permissions.\"\n   exit 1\nendif\n\n# -----------------------------------------\n# Grab the old EXPID, and other information\n# -----------------------------------------\n\nset  OLDEXPID=`awk '/^EXPID/ {print $2}' $CLONEDIR/HISTORY.rc`\nset OLDHOMDIR=`awk '/^setenv +HOMDIR/ {print $3}' $CLONEDIR/gcm_run.j`\nset OLDEXPDIR=`awk '/^setenv +EXPDIR/ {print $3}' $CLONEDIR/gcm_run.j`\nset   OLDUSER=`/bin/ls -l $CLONEDIR/gcm_run.j | awk '{print $3}'`\n\nsetenv ARCH      `uname`\nsetenv GEOSDIR  /`grep \"setenv GEOSDIR\" $CLONEDIR/gcm_run.j | cut -d'/' -f2-`\nsetenv GEOSSRC  ${GEOSDIR}\nsetenv GEOSBIN  ${GEOSDIR}/bin\nsetenv GEOSETC  ${GEOSDIR}/etc\nsetenv GEOSUTIL ${GEOSDIR}\nsetenv GCMVER   `cat ${GEOSETC}/.AGCM_VERSION`\n\n# -------------------------------------------------\n# Figure out how this person usually runs the model\n# -------------------------------------------------\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.4967\nContent: if ( $INSTALL_TARFILE == \"TRUE\" ) then\n\n   # Make a src directory under EXPDIR to hold current Experiment files\n   # ------------------------------------------------------------------\n   /bin/rm -rf ${EXPDIR}/src\n   mkdir   -p  ${EXPDIR}/src\n\n   echo \"Copying Build Source Code into ${C2}${EXPDIR}/src${CN}\"\n   # -----------------------------------------------------------\n   if (-e ${GEOSDEF}/src/${TARFILE_NAME}) then\n      cp ${GEOSDEF}/src/${TARFILE_NAME} ${EXPDIR}/src\n   else\n      echo \"${GEOSDEF}/src/${TARFILE_NAME} not found yet CMake was asked to make and install a tarfile.\"\n      echo \"Something went wrong.\"\n      exit 7\n   endif\n   echo \"\"\n\nendif\n\n#######################################################################\n\nexit\n\n#######################################################################\n#                         Clone old Experiment\n#######################################################################\n\nDOCLONE:\n\n#######################################################################\n#                    Enter Clone ID and Description\n#######################################################################\n\nOLDEXP:\necho\necho \"Enter the ${C1}location${CN} of the experiment to clone (where gcm_run.j is located):\"\nset CLONEDIR = $<\n\nif ( $CLONEDIR == \"\") then\n   goto OLDEXP\nelse if ( ! -d $CLONEDIR ) then\n   echo\n   echo \"Could not find ${CLONEDIR}\"\n   goto OLDEXP\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file5 (gcm_run.txt)\nRelevance: 0.3436\nContent: endif # is TSE_TMPDIR defined\n\ncd $SCRDIR\n\n#######################################################################\n#                   Set Experiment Run Parameters\n#######################################################################\n\nset       NX  = `grep '^\\s*NX:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset       NY  = `grep '^\\s*NY:'             $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_IM  = `grep '^\\s*AGCM_IM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_JM  = `grep '^\\s*AGCM_JM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  AGCM_LM  = `grep '^\\s*AGCM_LM:'        $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_IM  = `grep '^\\s*OGCM\\.IM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\nset  OGCM_JM  = `grep '^\\s*OGCM\\.JM_WORLD:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n{{ COUPLED }} set  OGCM_LM  = `grep '^\\s*OGCM\\.LM:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NX  = `grep '^\\s*OGCM\\.NX:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n{{ COUPLED }} set       NY  = `grep '^\\s*OGCM\\.NY:'       $HOMDIR/AGCM.rc | cut -d: -f2`\n\n# Calculate number of cores/nodes for IOSERVER\n# --------------------------------------------\n\nset USE_IOSERVER      = {{ USE_IOSERVER }}\nset NUM_OSERVER_NODES = `grep '^\\s*IOSERVER_NODES:'  $HOMDIR/AGCM.rc | cut -d: -f2`\nset NUM_BACKEND_PES   = `grep '^\\s*NUM_BACKEND_PES:' $HOMDIR/AGCM.rc | cut -d: -f2`\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.3227\nContent: setenv RUN_CMD \"{{ RUN_CMD }}\"\n\nsetenv GCMVER `cat $GEOSETC/.AGCM_VERSION`\necho   VERSION: $GCMVER\n\n#######################################################################\n#             Experiment Specific Environment Variables\n#######################################################################\n\n\nsetenv  EXPID   {{ EXPID }}\nsetenv  EXPDIR  {{ EXPDIR }}\nsetenv  HOMDIR  {{ HOMDIR }}\n\nsetenv  RSTDATE @RSTDATE\nsetenv  GCMEMIP @GCMEMIP\n\n#######################################################################\n#                 Create Experiment Sub-Directories\n#######################################################################\n\nif (! -e $EXPDIR/restarts   ) mkdir -p $EXPDIR/restarts\nif (! -e $EXPDIR/holding    ) mkdir -p $EXPDIR/holding\nif (! -e $EXPDIR/archive    ) mkdir -p $EXPDIR/archive\nif (! -e $EXPDIR/post       ) mkdir -p $EXPDIR/post\nif (! -e $EXPDIR/plot       ) mkdir -p $EXPDIR/plot\n\nif( $GCMEMIP == TRUE ) then\n    if (! -e $EXPDIR/restarts/$RSTDATE ) mkdir -p $EXPDIR/restarts/$RSTDATE\n    set SCRDIR_NAME = scratch.$RSTDATE\nelse\n    set SCRDIR_NAME = scratch\nendif\n\n# Handling of TSE_TMPDIR\n# ----------------------\n#\n# TSE_TMPDIR only exists at NCCS so first we check if it is defined\n\nif ( $?TSE_TMPDIR ) then\n\n   # Next, we might not want to always use TSE_TMPDIR as the scratch\n   # if we need a permanent scratch directory for debugging or other\n   # purposes. So we can set a flag USE_TSE_TMPDIR to TRUE if we want\n   # and we default to TRUE\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.2725\nContent: cd $SCRDIR\n/bin/rm -rf *\ncp -f  $EXPDIR/RC/* .\ncp     $EXPDIR/cap_restart .\ncp     $EXPDIR/linkbcs .\nif ($GIGATRAJ != \"\") then\n   cp   $EXPDIR/$GIGATRAJ .\nendif\ncp -f  $HOMDIR/*.rc .\ncp -f  $HOMDIR/*.nml .\ncp -f  $HOMDIR/*.yaml .\ncp     $GEOSBIN/bundleParser.py .\n\ncp -f  $HOMDIR/RC.ww3/mod_def.* .\ncp -f  $HOMDIR/RC.ww3/ww3*.nml .\n\ncat fvcore_layout.rc >> input.nml\nif (-z input.nml) then\n   echo \"try cat for input.nml again\"\n   cat fvcore_layout.rc >> input.nml\nendif\nif (-z input.nml) then\n   echo \"input.nml is zero-length\"\n   exit 0\nendif\n\n{{ MOM6 }}cp -f  $HOMDIR/MOM_input .\n{{ MOM6 }}cp -f  $HOMDIR/MOM_override .\n{{ CICE6 }}cp -f  $HOMDIR/ice_in .\n\nif( $GCMEMIP == TRUE ) then\n    cp -f  $EXPDIR/restarts/$RSTDATE/cap_restart .\n    cp -f  $EXPDIR/restarts/$RSTDATE/CAP.rc .\nendif\n\nset END_DATE  = `grep '^\\s*END_DATE:'     CAP.rc | cut -d: -f2`\nset NUM_SGMT  = `grep '^\\s*NUM_SGMT:'     CAP.rc | cut -d: -f2`\nset FSEGMENT  = `grep '^\\s*FCST_SEGMENT:' CAP.rc | cut -d: -f2`\nset USE_SHMEM = `grep '^\\s*USE_SHMEM:'    CAP.rc | cut -d: -f2`\n\n#######################################################################\n#              Create HISTORY Collection Directories\n#######################################################################\n\nset collections = ''\nforeach line (\"`cat HISTORY.rc`\")\n   set firstword  = `echo $line | awk '{print $1}'`\n   set firstchar  = `echo $firstword | cut -c1`\n   set secondword = `echo $line | awk '{print $2}'`\n\n   if ( $firstword == \"::\" ) goto done\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.2644\nContent: # Copy Renamed Final Checkpoints to RESTARTS directory\n# ----------------------------------------------------\n    set  restarts = `/bin/ls -1 $EXPID.*_rst.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.*`\nforeach  restart ($restarts)\ncp $restart ${EXPDIR}/restarts &\nend\nwait\n\n# Remove EXPID from RESTART name\n# ------------------------------\n    set  restarts = `/bin/ls -1 $EXPID.*_rst.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.*`\nforeach  restart ($restarts)\n$GEOSBIN/stripname $EXPID. '' $restart\nend\n\n# Remove DATE and VERSION Stamps from RESTART name\n# ------------------------------------------------\n    set  restarts = `/bin/ls -1 *_rst.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.*`\nforeach  restart ($restarts)\n$GEOSBIN/stripname .${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.\\* '' $restart\nend\n\n# WW3 restarts - assumes that there is at least one NEW restart file\n# ------------------------------------------------------------------\nif( $wavewatch ) then\n\n    set ww3checkpoint  = `/bin/ls -1 restart[0-9][0-9][0-9].ww3 | sort -n | tail -n 1`\n    set rst_ww3 = \"restart.ww3\"\n    if ( $#ww3checkpoint != 0 ) /bin/mv -f $ww3checkpoint $rst_ww3\n    cp $rst_ww3 ${EXPDIR}/restarts/$EXPID.${rst_ww3}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}.bin\n\n    # remove intermediate restarts\n    set ww3checkpoint  = `/bin/ls -1 restart[0-9][0-9][0-9].ww3 | sort -n | tail -n 1`\n    if ( $#ww3checkpoint != 0 ) /bin/rm  ./restart[0-9][0-9][0-9].ww3\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.2586\nContent: {{ COUPLED }} /bin/mkdir INPUT\n{{ COUPLED }} cp $EXPDIR/RESTART/* INPUT\n\n# Copy and Tar Initial Restarts to Restarts Directory\n# ---------------------------------------------------\nset edate = e`cat cap_restart | cut -c1-8`_`cat cap_restart | cut -c10-11`z\nset numrs = `/bin/ls -1 ${EXPDIR}/restarts/*${edate}* | wc -l`\nif($numrs == 0) then\n   foreach rst ( $rst_file_names )\n      if( -e $rst & ! -e ${EXPDIR}/restarts/$EXPID.${rst}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV} ) then\n            cp $rst ${EXPDIR}/restarts/$EXPID.${rst}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV} &\n      endif\n   end\n   wait\n{{ COUPLED }}    cp -r $EXPDIR/RESTART ${EXPDIR}/restarts/RESTART.${edate}\n   # WW3 restart file\n   if( $wavewatch ) then\n       set rst_ww3 = \"restart.ww3\"\n       if( -e ${rst_ww3} ) cp ${rst_ww3}  ${EXPDIR}/restarts/$EXPID.${rst_ww3}.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}\n   endif\n   cd $EXPDIR/restarts\n      {{ DATAOCEAN }} tar cf  restarts.${edate}.tar $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}\n      {{ COUPLED }} tar cvf  restarts.${edate}.tar $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV} RESTART.${edate}\n     /bin/rm -rf `/bin/ls -d -1     $EXPID.*.${edate}.${GCMVER}.${BCTAG}_${BCRSLV}`\n     {{ COUPLED }} /bin/rm -rf RESTART.${edate}\n   cd $SCRDIR\nendif\n"}}


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_EgSsX2lXRnaebIVnSwRMmQ","name":"file_search","args":"{\"query\":\"microphysics physics package CLDMICRO GFDL BACM MG2\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.4065\nContent: # Set Default Readers and Writers\n# -------------------------------\n     set NUM_READERS = 1\n     set NUM_WRITERS = 1\n\n# Set default CONVPAR_OPTION to GF\n# (set to NONE at C2880 and C5760)\n# --------------------------------\n     set CONVPAR_OPTION = GF\n\n# Default Run Parameters\n# ----------------------\nsource $BINDIR/set_resolution_params.csh $AGCM_IM $CLDMICRO $OGCM $OCNMODEL\n\nset OGCM_IS_FCST = 0\nset FVCUBED         = \"\"\nset AGCM_GRIDNAME   = \"PE${AGCM_IM}x${AGCM_JM}-CF\"\nif( ${OGRIDTYP} == 'CF' ) then\n   set OGCM_GRIDNAME   = \"OC${OGCM_IM}x${OGCM_JM}-${OGRIDTYP}\"\nelse\n    if( \"$OCNMODEL\" == \"MIT\" ) then\n        set OGCM_GRIDNAME   = \"${OGRIDTYP}${OGCM_IM}x${OGCM_JM}-${OGRIDTYP}\"\n    else\n        set OGCM_GRIDNAME   = \"PE${OGCM_IM}x${OGCM_JM}-${OGRIDTYP}\"\n    endif\nendif\nset BCSRES          = \"${ATMOS_RES}_${OCEAN_RES}\"\nset RES_DATELINE    = '${AGCM_IM}x${AGCM_JM}'\nset TILEDATA        = \"${ATMOS_RES}_${OCEAN_RES}_Pfafstetter.til\"\nset TILEBIN         = \"${ATMOS_RES}_${OCEAN_RES}_Pfafstetter.TIL\"\nif( $HIST_IM >= $OGCM_IM ) then\n   set INTERPOLATE_SST = 1\nelse\n   set INTERPOLATE_SST = 0\nendif\n\nset BEG_DATE =  '18910301 000000'\nset END_DATE =  '29990302 210000'\nset JOB_SGMT = \"$JOB_SGMT 000000\"\n\n#######################################################################\n#           Setting for Microphysics                                  #\n#######################################################################\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.3947\nContent: ASKMP:\n\necho \"Enter Choice for Atmospheric Model ${C1}Microphysics${CN}: (Default: GFDL_1M)\"\necho \"   ${C2}BACM_1M  --  3-phase 1-moment Bacmeister et al${CN}\"\necho \"   ${C2}GFDL_1M  --  6-phase 1-moment Geophysical Fluid Dynamics Laboratory${CN}\"\necho \"   ${C2}MGB2_2M  --  5 or 6-phase 2-moment Morrison & Gettleman${CN}\"\nset   CLDMICRO = $<\nif( .$CLDMICRO == . ) then\n   set CLDMICRO = \"GFDL_1M\"\nelse\n   set CLDMICRO = `echo $CLDMICRO | tr \"[:lower:]\" \"[:upper:]\"`\n   if( \"$CLDMICRO\" != \"BACM_1M\" & \\\n       \"$CLDMICRO\" != \"GFDL_1M\" & \\\n       \"$CLDMICRO\" != \"MGB2_2M\"  ) then\n       echo\n       echo \"${C1}Microphysics${CN} must be one of the options below!\"\n       goto ASKMP\n   endif\nendif\n\n#######################################################################\n#            Test to see if you want to use ioserver\n#######################################################################\n\nASKIOS:\n\nif( $HRCODE == 'c180'  | \\\n    $HRCODE == 'c360'  | \\\n    $HRCODE == 'c720'  | \\\n    $HRCODE == 'c1120' | \\\n    $HRCODE == 'c1440' | \\\n    $HRCODE == 'c2880' | \\\n    $HRCODE == 'c5760' | \\\n    $HRCODE == 'c270'  | \\\n    $HRCODE == 'c540'  | \\\n    $HRCODE == 'c1080' | \\\n    $HRCODE == 'c1536' | \\\n    $HRCODE == 'c2160' ) then\n\n    set DEFAULT_DO_IOS = TRUE\n    echo \"Do you wish to ${C1}IOSERVER${CN}? (Default: ${C2}YES${CN} or ${C2}TRUE${CN})\"\nelse\n    set DEFAULT_DO_IOS = FALSE\n    echo \"Do you wish to ${C1}IOSERVER${CN}? (Default: ${C2}NO${CN} or ${C2}FALSE${CN})\"\nendif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.3711\nContent: set BACM_1M_ = \"#\"\nif ( \"$CLDMICRO\" == \"BACM_1M\" ) then\n   set BACM_1M_ = \"\"\nendif\n\nset GFDL_1M_ = \"#\"\nif ( \"$CLDMICRO\" == \"GFDL_1M\" ) then\n   set GFDL_1M_ = \"\"\nendif\n\nset MGB2_2M_ = \"#\"\nif ( \"$CLDMICRO\" == \"MGB2_2M\" ) then\n   set MGB2_2M_ = \"\"\nendif\n\n# BACM_1M and GFDL do not use WSUB_CLIM, so this eliminates a regrid\nif ( \"$CLDMICRO\" == \"BACM_1M\" | \"$CLDMICRO\" == \"GFDL_1M\" ) then\n   set MP_TURN_OFF_WSUB_EXTDATA = \"\"\nelse\n   set MP_TURN_OFF_WSUB_EXTDATA = \"#DELETE#\"\nendif\n\n#######################################################################\n#           Check for land surface and runoff routing  models         #\n#######################################################################\n\n# Enter Land Surface Model Boundary Conditions\n# -----------------------------------------------------------\nLSM_BCS:\n\n# If we are running DATA_ATMOS, we can skip the Land bits, but we must still fill\n# things out with something. So we use the default Land settings.\n\nif ($DATA_ATMOS == TRUE) then\n  set LSM_BCS = \"NL3\"\n  set LSM_CHOICE  = 1\n  set LSM_BCS      = \"NL3\"\n  set LSM_PARMS    = \"\"\n  set EMIP_BCS_IN  = \"NL3\"\n  set EMIP_OLDLAND = \"#DELETE\"\n  set EMIP_NEWLAND = \"\"\n  set EMIP_MERRA2  = \"MERRA2_NewLand\"\n  set HIST_CATCHCN   = \"#DELETE\"\n  set GCMRUN_CATCHCN = \"#DELETE\"\n  set GWD_IN_BCS   = \"FALSE\"\nelse\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.3269\nContent: if( $HRCODE != 'c12'   & \\\n    $HRCODE != 'c24'   & \\\n    $HRCODE != 'c48'   & \\\n    $HRCODE != 'c90'   & \\\n    $HRCODE != 'c180'  & \\\n    $HRCODE != 'c360'  & \\\n    $HRCODE != 'c720'  & \\\n    $HRCODE != 'c1120' & \\\n    $HRCODE != 'c1440' & \\\n    $HRCODE != 'c2880' & \\\n    $HRCODE != 'c5760' & \\\n    $HRCODE != 'c270'  & \\\n    $HRCODE != 'c540'  & \\\n    $HRCODE != 'c1080' & \\\n    $HRCODE != 'c1536' & \\\n    $HRCODE != 'c2160' ) goto HRCODE\n\nset Resolution = $HRCODE\n\nset DYCORE  = FV3\nset AGCM_NF = 6\nset GRID_TYPE = \"Cubed-Sphere\"\nif (`echo $Resolution[1] | cut -b1` == \"c\" ) then\n   set  AGCM_IM = $Resolution[1]\nelse\n   set  AGCM_IM = \"c$Resolution[1]\"\nendif\n\n# We make a variable here so we can easily discriminate for CS ocean support below\nif ( $AGCM_IM == 'c12' || $AGCM_IM == 'c24' || $AGCM_IM == 'c48' ) then\n   set LOW_ATM_RES = TRUE\nelse\n   set LOW_ATM_RES = FALSE\nendif\n\n# These are superfluous for GCM, but needed for SCM (considered latlon)\nset LATLON_AGCM = \"#DELETE\"\nset CUBE_AGCM = \"\"\n\necho \"Enter the Atmospheric Model ${C1}Vertical Resolution${CN}: ${C2}LM${CN} (Default: 181)\"\nset   AGCM_LM = $<\nif( .$AGCM_LM == . ) then\n  set AGCM_LM = 181\nendif\n\n\n#######################################################################\n#                 Choose microphysics option\n#######################################################################\n\nASKMP:\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.3016\nContent: s/{{ INTERPOLATE_SST }}/$INTERPOLATE_SST/g\ns/{{ HIST_IM }}/$HIST_IM/g\ns/{{ HIST_JM }}/$HIST_JM/g\ns/{{ CLIM_IM }}/$CLIM_IM/g\ns/{{ CLIM_JM }}/$CLIM_JM/g\n\ns/{{ ISCCP_SATSIM }}/1/g\ns/{{ MODIS_SATSIM }}/0/g\ns/{{ RADAR_SATSIM }}/0/g\ns/{{ LIDAR_SATSIM }}/0/g\ns/{{ MISR_SATSIM }}/0/g\ns/{{ SATSIM }}/0/g\n\ns/{{ USE_SKIN_LAYER }}/1/g\ns/{{ ANALYZE_TS }}/0/g\n\ns/{{ LSM_CHOICE }}/$LSM_CHOICE/g\n\ns/{{ MP_TURN_OFF_WSUB_EXTDATA }}/$MP_TURN_OFF_WSUB_EXTDATA/g\n\ns?{{ BACM_1M_ }}?$BACM_1M_?g\ns?{{ GFDL_1M_ }}?$GFDL_1M_?g\ns?{{ MGB2_2M_ }}?$MGB2_2M_?g\n\ns?{{ PRELOAD_COMMAND }}?$PRELOAD_COMMAND?g\ns?{{ LD_LIBRARY_PATH_CMD }}?$LD_LIBRARY_PATH_CMD?g\ns?{{'{'}}{{LD_LIBRARY_PATH_CMD}}{{'}'}}?\\{$LD_LIBRARY_PATH_CMD\\}?g\ns?{{ RUN_CMD }}?$RUN_CMD?g\n\ns?{{ MODELATM }}?$MODELATM?g\ns?{{ USE_DATA_ATM4OCN }}?$USE_DATA_ATM4OCN?g\n\nEOF\n\n# Added FV3/GFDL-MP Specific Parameters\n# -------------------------------------\n\ncat >> $HOMDIR/sedfile << EOF\n\ns?{{ FV_SCHMIDT }}?$SCHMIDT?g\ns?{{ FV_STRETCH_FAC }}?$STRETCH_FAC?g\ns?{{ FV_TARGET_LON }}?$TARGET_LON?g\ns?{{ FV_TARGET_LAT }}?$TARGET_LAT?g\n\nEOF\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file5 (gcm_run.txt)\nRelevance: 0.3002\nContent: {{ MP_TURN_OFF_WSUB_EXTDATA }}# 1MOM and GFDL microphysics do not use WSUB_CLIM\n{{ MP_TURN_OFF_WSUB_EXTDATA }}# -------------------------------------------------\nif ($EXTDATA2G_TRUE == 0 ) then\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/mv WSUB_ExtData.rc WSUB_ExtData.tmp\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}cat WSUB_ExtData.tmp | sed -e '/^WSUB_CLIM/ s#ExtData.*#/dev/null#' > WSUB_ExtData.rc\nelse\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/mv WSUB_ExtData.yaml WSUB_ExtData.tmp\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}cat WSUB_ExtData.tmp | sed -e '/collection:/ s#WSUB_SWclim.*#/dev/null#' > WSUB_ExtData.yaml\nendif\n{{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/rm WSUB_ExtData.tmp\n\n# Generate the complete ExtData.rc\n# --------------------------------\nif(-e ExtData.rc )    /bin/rm -f   ExtData.rc\nset  extdata_files = `/bin/ls -1 *_ExtData.rc`\n\n# Switch to MODIS v6.1 data after Nov 2021\nif( $EXTDATA2G_TRUE == 0 ) then\n   set MODIS_Transition_Date = 20211101\n   if ( ${EMISSIONS} == OPS_EMISSIONS && ${MODIS_Transition_Date} <= $nymdc ) then\n       cat $extdata_files | sed 's|\\(qfed2.emis_.*\\).006.|\\1.061.|g' > ExtData.rc\n   else\n   cat $extdata_files > ExtData.rc\n   endif\nendif\n\nif( $EXTDATA2G_TRUE == 1 ) then\n\n  $GEOSBIN/construct_extdata_yaml_list.py GEOS_ChemGridComp.rc\n  touch ExtData.rc\n\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.2494\nContent: $GEOSBIN/construct_extdata_yaml_list.py GEOS_ChemGridComp.rc\n  touch ExtData.rc\n\nendif\n\n# Move GOCART to use RRTMGP Bands\n# -------------------------------\n# UNCOMMENT THE LINES BELOW IF RUNNING RRTMGP\n#\nset instance_files = `/bin/ls -1 *_instance*.rc`\nforeach instance ($instance_files)\n   /bin/mv $instance $instance.tmp\n   cat $instance.tmp | sed -e '/\\bRRTMG\\b/ s#RRTMG#RRTMGP#' > $instance\n   /bin/rm $instance.tmp\nend\n\n# Link Boundary Conditions for Appropriate Date\n# ---------------------------------------------\nsetenv YEAR $yearc\n./linkbcs\n\n# Get proper ridge scheme GWD internal restart\n# --------------------------------------------\nif ( $rst_by_face == YES ) then\n  echo \"WARNING: The generated gwd_internal_face_x_rst are used\"\n  #foreach n (1 2 3 4 5 6)\n    #/bin/rm gwd_internal_face_${n}_rst\n    #/bin/cp {{ GWDRSDIR }}/gwd_internal_c${AGCM_IM}_face_${n} gwd_internal_face_${n}_rst\n  #end\nelse\n  if (! -e gwd_internal_rst) then\n    echo \"WARNING: gwd_internal_rst not found. Setting NCAR_NRDG to 0\"\n    # Now, if the user has already set an NCAR_NRDG value, we need to\n    # change it to 0. If they haven't set it, we need to add it to the\n    # AGCM.rc file.\n    if ( `grep -c \"NCAR_NRDG:\" AGCM.rc` == 0 ) then\n      echo \"NCAR_NRDG: 0\" >> AGCM.rc\n    else\n      sed -i '/NCAR_NRDG:/c\\NCAR_NRDG: 0' AGCM.rc\n    endif\n  endif\nendif\n\nif (! -e tile.bin) then\n$GEOSBIN/binarytile.x tile.data tile.bin\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.2483\nContent: # If it is 39, we are using MERRA2OX\nif ( $PCHEM_CLIM_YEARS == 39 ) then\n\n   # Grab the date from cap_restart\n   set YEARMON = `cat cap_restart | cut -c1-6`\n\n   # Set a magic date\n   set MERRA2OX_END_DATE = \"201706\"\n\n   # String comparison seems to work here...\n   if ( $YEARMON > $MERRA2OX_END_DATE ) then\n      echo \"You seem to be using MERRA2OX pchem species file, but your simulation date [${YEARMON}] is after 201706. This file is only valid until this time.\"\n      exit 2\n   endif\nendif\n\n# Environment variables for MPI, etc\n# ----------------------------------\n\n{{ SETENVS }}\n\n{{ MPT_SHEPHERD }}\n\n# Run bundleParser.py\n#---------------------\npython3 bundleParser.py\n\n# If REPLAY, link necessary forcing files\n# ---------------------------------------\nset  REPLAY_MODE = `grep '^\\s*REPLAY_MODE:' AGCM.rc | cut -d: -f2`\nif( $REPLAY_MODE == 'Exact' | $REPLAY_MODE == 'Regular' ) then\n\n     set ANA_EXPID    = `grep '^\\s*REPLAY_ANA_EXPID:'    AGCM.rc | cut -d: -f2`\n     set ANA_LOCATION = `grep '^\\s*REPLAY_ANA_LOCATION:' AGCM.rc | cut -d: -f2`\n\n     set REPLAY_FILE        = `grep '^\\s*REPLAY_FILE:'   AGCM.rc | cut -d: -f2`\n     set REPLAY_FILE09      = `grep '^\\s*REPLAY_FILE09:' AGCM.rc | cut -d: -f2`\n     set REPLAY_FILE_TYPE   = `echo $REPLAY_FILE           | cut -d\"/\" -f1 | grep -v %`\n     set REPLAY_FILE09_TYPE = `echo $REPLAY_FILE09         | cut -d\"/\" -f1 | grep -v %`\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.2312\nContent: #!/bin/csh -f\n\n#######################################################################\n#                     Batch Parameters for Run Job\n#######################################################################\n\n#{{ BATCH_TIME }}{{ RUN_T }}\n#{{ RUN_P }}\n#{{ BATCH_JOBNAME }}{{ RUN_N }}\n#{{ RUN_Q }}\n#{{ BATCH_GROUP }}\n#{{ BATCH_JOINOUTERR }}\n#@BATCH_NAME -o gcm_run.o@RSTDATE\n\n#######################################################################\n#                         System Settings\n#######################################################################\n\numask 022\n\nlimit stacksize unlimited\n\n#######################################################################\n#           Architecture Specific Environment Variables\n#######################################################################\n\nsetenv ARCH `uname`\n\nsetenv SITE             {{ SITE }}\nsetenv GEOSDIR          {{ GEOSDIR }}\nsetenv GEOSBIN          {{ GEOSBIN }}\nsetenv GEOSETC          {{ GEOSETC }}\nsetenv GEOSUTIL         {{ GEOSSRC }}\n\nsource $GEOSBIN/g5_modules\nsetenv {{ LD_LIBRARY_PATH_CMD }} \"${LD_LIBRARY_PATH}:${GEOSDIR}/lib\"\n# We only add BASEDIR to the {{ LD_LIBRARY_PATH_CMD }} if BASEDIR is defined (i.e., not running with Spack)\nif ( $?BASEDIR ) then\n    setenv {{ LD_LIBRARY_PATH_CMD }} \"${{'{'}}{{LD_LIBRARY_PATH_CMD}}{{'}'}}:${BASEDIR}/${ARCH}/lib\"\n    setenv PATH \"${PATH}:${BASEDIR}/${ARCH}/bin\"\nendif\n\nsetenv RUN_CMD \"{{ RUN_CMD }}\"\n\nsetenv GCMVER `cat $GEOSETC/.AGCM_VERSION`\necho   VERSION: $GCMVER\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.2223\nContent: {{ SINGULARITY_BUILD }} #######################################################################\n{{ SINGULARITY_BUILD }} #             Settings for Singularity - EXPERIMENTAL\n{{ SINGULARITY_BUILD }} #######################################################################\n{{ SINGULARITY_BUILD }}\n{{ SINGULARITY_BUILD }} # Based on work on discover, to run you need to load the same compiler\n{{ SINGULARITY_BUILD }} # and MPI to match those in the container. For example, if your container was\n{{ SINGULARITY_BUILD }} # built with:\n{{ SINGULARITY_BUILD }} #   GNU 11.2.0\n{{ SINGULARITY_BUILD }} #   Intel Fortran 2021.6.0 (aka Intel oneAPI 2022.1.0)\n{{ SINGULARITY_BUILD }} #   Intel MPI 2021.6.0 (aka Intel oneAPI 2022.1.0)\n{{ SINGULARITY_BUILD }} # then you would need to load:\n{{ SINGULARITY_BUILD }} #   source /usr/share/modules/init/csh\n{{ SINGULARITY_BUILD }} #   module purge\n{{ SINGULARITY_BUILD }} #   module load comp/gcc/11.2.0\n{{ SINGULARITY_BUILD }} #   module load comp/intel/2021.6.0\n{{ SINGULARITY_BUILD }} #   module load mpi/impi/2021.6.0\n{{ SINGULARITY_BUILD }} #\n{{ SINGULARITY_BUILD }} # And then also append ${GEOSDIR}/lib to LD_LIBRARY_PATH\n{{ SINGULARITY_BUILD }} #   setenv LD_LIBRARY_PATH ${LD_LIBRARY_PATH}:${GEOSDIR}/lib\n{{ SINGULARITY_BUILD }} #\n{{ SINGULARITY_BUILD }} # For now we use the fact that on discover we can source g5_modules\n{{ SINGULARITY_BUILD }} #\n{{ SINGULARITY_BUILD }} # If you are using singularity, set the path to the singularity sandbox here\n"}}


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_q3g6hFaDS8GH3HhChoLC1A","name":"file_search","args":"{\"query\":\"replay mode analysis MERRA2 forcing data assimilation\"}","type":"tool_call","progress":1,"output":"File: gcm_run.txt\nAnchor: \\ue202turn0file0 (gcm_run.txt)\nRelevance: 0.4870\nContent: cd $EXPDIR/restarts/$RSTDATE\n\ncp $HOMDIR/CAP.rc CAP.rc.orig\nawk '{$1=$1};1' < CAP.rc.orig > CAP.rc\n\nset year  = `echo $RSTDATE | cut -d_ -f1 | cut -b1-4`\nset month = `echo $RSTDATE | cut -d_ -f1 | cut -b5-6`\n\n# Copy Restarts from v11.5.2 REPLAY to MERRA-2\n# ----------------------------------------------\nln -s /discover/nobackup/projects/gmao/geos_itv/sdrabenh/REMIP_Experiments/v11.5.2_L072_C180_M2_REMIP/restarts/restarts.e${year}${month}10_21z.tar .\ntar -xvf restarts.e${year}${month}10_21z.tar --wildcards \"*_internal_rst*\"\n\n# Regrid v11.5.2 Restarts\n# ------------------------------------------------\nset RSTID = `/bin/ls *catch* | /bin/grep -Po '^.*(?=\\.\\w+_rst\\.)'`\nset day   = `/bin/ls *catch* | /bin/grep -Po '(?<=\\d{6})\\d{2}(?=_21z)'`\n$GEOSBIN/remap_restarts.py command_line -np -ymdh ${year}${month}${day}21 -grout C${AGCM_IM} -levsout ${AGCM_LM} -out_dir . -rst_dir . -expid $RSTID -bcvin NL3 -oceanin 1440x720 -in_bc_base /discover/nobackup/projects/gmao/bcs_shared/fvInput/ExtData/esm/tiles -newid regrid -nobkg -nolcv -bcvout {{ LSMBCS }} -rs 3 -oceanout {{ OCEANOUT }} -out_bc_base {{ BC_BASE }}\n\n     set IMC = $AGCM_IM\nif(     $IMC < 10 ) then\n     set IMC = 000$IMC\nelse if($IMC < 100) then\n     set IMC = 00$IMC\nelse if($IMC < 1000) then\n     set IMC = 0$IMC\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file1 (gcm_run.txt)\nRelevance: 0.4045\nContent: # If it is 39, we are using MERRA2OX\nif ( $PCHEM_CLIM_YEARS == 39 ) then\n\n   # Grab the date from cap_restart\n   set YEARMON = `cat cap_restart | cut -c1-6`\n\n   # Set a magic date\n   set MERRA2OX_END_DATE = \"201706\"\n\n   # String comparison seems to work here...\n   if ( $YEARMON > $MERRA2OX_END_DATE ) then\n      echo \"You seem to be using MERRA2OX pchem species file, but your simulation date [${YEARMON}] is after 201706. This file is only valid until this time.\"\n      exit 2\n   endif\nendif\n\n# Environment variables for MPI, etc\n# ----------------------------------\n\n{{ SETENVS }}\n\n{{ MPT_SHEPHERD }}\n\n# Run bundleParser.py\n#---------------------\npython3 bundleParser.py\n\n# If REPLAY, link necessary forcing files\n# ---------------------------------------\nset  REPLAY_MODE = `grep '^\\s*REPLAY_MODE:' AGCM.rc | cut -d: -f2`\nif( $REPLAY_MODE == 'Exact' | $REPLAY_MODE == 'Regular' ) then\n\n     set ANA_EXPID    = `grep '^\\s*REPLAY_ANA_EXPID:'    AGCM.rc | cut -d: -f2`\n     set ANA_LOCATION = `grep '^\\s*REPLAY_ANA_LOCATION:' AGCM.rc | cut -d: -f2`\n\n     set REPLAY_FILE        = `grep '^\\s*REPLAY_FILE:'   AGCM.rc | cut -d: -f2`\n     set REPLAY_FILE09      = `grep '^\\s*REPLAY_FILE09:' AGCM.rc | cut -d: -f2`\n     set REPLAY_FILE_TYPE   = `echo $REPLAY_FILE           | cut -d\"/\" -f1 | grep -v %`\n     set REPLAY_FILE09_TYPE = `echo $REPLAY_FILE09         | cut -d\"/\" -f1 | grep -v %`\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.3559\nContent: if( $HRCODE != 'o1' & \\\n        $HRCODE != 'o2' & \\\n        $HRCODE != 'o3' & \\\n        $HRCODE != 'cs' ) goto DORSLV\n    if( $HRCODE == 'o1' ) then\n        set Resolution = `echo  360  180`\n        set OGCM_IM  = $Resolution[1]\n        set OGCM_JM  = $Resolution[2]\n        set OGCM_GRID_TYPE = LatLon\n        set OGCM_NF = 1\n        set OCEAN_TAG = Reynolds\n        set SSTNAME  = SST\n        set OCEANOUT = \"360x180\"\n        set SSTFILE  = dataoceanfile_MERRA_sst_1971-current.${OGCM_IM}x${OGCM_JM}.LE\n        set ICEFILE  = dataoceanfile_MERRA_fraci_1971-current.${OGCM_IM}x${OGCM_JM}.LE\n        set KPARFILE = SEAWIFS_KPAR_mon_clim.${OGCM_IM}x${OGCM_JM}\n        set OGRIDTYP = \"DE\"\n        set LATLON_OGCM = \"\"\n        set CUBE_OGCM = \"#DELETE\"\n        set OSTIA    = \"#DELETE\"\n        set DATAOCEAN = \"\"\n    endif\n    if( $HRCODE == 'o2' ) then\n        set Resolution = `echo 1440 720`\n        set OGCM_IM  = $Resolution[1]\n        set OGCM_JM  = $Resolution[2]\n        set OGCM_GRID_TYPE = LatLon\n        set OGCM_NF = 1\n        set OCEAN_TAG = MERRA-2\n        set SSTNAME  = MERRA2\n        set OCEANOUT = \"1440x720\"\n        set SSTFILE  = dataoceanfile_MERRA2_SST.${OGCM_IM}x${OGCM_JM}.\\${YEAR}.data\n        set ICEFILE  = dataoceanfile_MERRA2_ICE.${OGCM_IM}x${OGCM_JM}.\\${YEAR}.data\n        set KPARFILE = SEAWIFS_KPAR_mon_clim.${OGCM_IM}x${OGCM_JM}\n        set OGRIDTYP = \"DE\"\n        set LATLON_OGCM = \"\"\n        set CUBE_OGCM = \"#DELETE\"\n        set OSTIA    = \"\"\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file3 (gcm_setup.txt)\nRelevance: 0.3249\nContent: setenv BOUNDARY_DIR /nobackup/gmao_SIteam/ModelData\n              setenv BC_BASE ${BOUNDARY_DIR}/bcs_shared/fvInput/ExtData/esm/tiles\n              setenv BCSDIR  ${BC_BASE}/${LSM_BCS}                                                                         # location of Boundary Conditions\n              setenv REPLAY_ANA_EXPID    ONLY_MERRA2_SUPPORTED                                                             # Default Analysis Experiment for REPLAY\n              setenv REPLAY_ANA_LOCATION ONLY_MERRA2_SUPPORTED                                                             # Default Analysis Location   for REPLAY\n              setenv M2_REPLAY_ANA_LOCATION ${BOUNDARY_DIR}/merra2/data                                                    # Default Analysis Location   for M2 REPLAY\n\n              setenv BCS_INPUT_BASE ${BOUNDARY_DIR}/bcs_shared/make_bcs_inputs/atmosphere     # Base of the new topography layout\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.3158\nContent: s?{{ CHECKPOINT_TYPE }}?default?g\n\ns?{{ OGCM_NX }}?$OGCM_NX?g\ns?{{ OGCM_NY }}?$OGCM_NY?g\ns?{{ OGCM_NPROCS }}?$OGCM_NPROCS?g\n\ns?{{ OBSERVER_FRQ }}?0?g\ns?^[ \\t]*RECORD_?#RECORD_?g\n\ns?{{ DASTUNING }}?#?g\n\ns?{{ FORCEDAS }}?$FORCEDAS?g\ns?{{ FORCEGCM }}?$FORCEGCM?g\ns?{{ COUPLED }}?$COUPLED?g\ns?{{ CLDMICRO }}?$CLDMICRO?g\ns?{{ MOM5 }}?$MOM5?g\ns?{{ MOM6 }}?$MOM6?g\ns?{{ OCNMODEL }}?$OCNMODEL?g\ns?{{ CICE4 }}?$CICE4?g\ns?{{ CICE6 }}?$CICE6?g\ns?{{ HIST_CICE4 }}?$HIST_CICE4?g\ns?{{ MIT }}?$MIT?g\ns?{{ DATAOCEAN }}?$DATAOCEAN?g\ns?{{ OPS_SPECIES }}?$OPS_SPECIES?g\ns?{{ CMIP_SPECIES }}?$CMIP_SPECIES?g\ns?{{ MERRA2OX_SPECIES }}?$MERRA2OX_SPECIES?g\ns?{{ FVCUBED }}?$FVCUBED?g\ns?{{ HIST_GOCART }}?$HIST_GOCART?g\ns?{{ HIST_CATCHCN }}?$HIST_CATCHCN?g\ns?{{ GCMRUN_CATCHCN }}?$GCMRUN_CATCHCN?g\ns?{{ EMIP_OLDLAND }}?$EMIP_OLDLAND?g\ns?{{ EMIP_NEWLAND }}?$EMIP_NEWLAND?g\ns?{{ LSM_PARMS }}?$LSM_PARMS?g\ns?{{ OCEAN_NAME }}?$OCEAN_NAME?g\ns?{{ OCEAN_PRELOAD }}?$OCEAN_PRELOAD?g\n\ns?{{ _4DIAUDAS }}?#DELETE?g\ns?{{ REGULAR_REPLAY_GMAO }}?#?g\ns?{{ REGULAR_REPLAY_NCEP }}?#DELETE?g\ns?{{ REGULAR_REPLAY_ECMWF }}?#DELETE?g\ns?{{ REGULAR_REPLAY }}?#?g\ns?ana4replay.eta.%y4%m2%d2_%h2z.nc4?/discover/nobackup/projects/gmao/merra2/data/ana/MERRA2_all/Y%y4/M%m2/MERRA2.ana.eta.%y4%m2%d2_%h2z.nc4?g\n\ns?{{ REPLAY_ANA_EXPID }}?$REPLAY_ANA_EXPID?g\ns?{{ REPLAY_ANA_LOCATION }}?$REPLAY_ANA_LOCATION?g\ns?{{ M2_REPLAY_ANA_LOCATION }}?$M2_REPLAY_ANA_LOCATION?g\n\ns?{{ OX_RELAXTIME }}?$OX_RELAXTIME?g\ns?{{ PCHEM_CLIM_YEARS }}?$PCHEM_CLIM_YEARS?g\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file5 (gcm_setup.txt)\nRelevance: 0.2777\nContent: set EMIP_MERRA2  = \"MERRA2_NewLand\"\n    set GWD_IN_BCS   = \"TRUE\"\nelse\n    echo\n    echo \"${C1} Land Surface Boundary Conditions${CN} must be set equal to ${C2}ICA (Icarus)${CN}, ${C2}NL3 (Icarus-NLv3)${CN}, ${C2}v14${CN} (v14_BETA) or ${C2}v12${CN}!\"\n    goto LSM_BCS\nendif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.2756\nContent: if (! -e tile.bin) then\n$GEOSBIN/binarytile.x tile.data tile.bin\nendif\n\n# If running in dual ocean mode, link sst and fraci data here\n#set yy  = `cat cap_restart | cut -c1-4`\n#echo $yy\n#ln -sf $SSTDIR/dataoceanfile_MERRA2_SST.${OGCM_IM}x${OGCM_JM}.${yy}.data sst.data\n#ln -sf $SSTDIR/dataoceanfile_MERRA2_ICE.${OGCM_IM}x${OGCM_JM}.${yy}.data fraci.data\n\n{{ CICE6 }} #detect exisistence of certain fields in CICE6 restart\n{{ CICE6 }} ncdump -h INPUT/iced.nc | grep 'apnd' > /dev/null\n{{ CICE6 }} if( $status == 0 ) then\n{{ CICE6 }}    echo 'pond state in restart, turn on restart flag if not already'\n{{ CICE6 }}    sed -i -E 's/^[[:space:]]*restart_pond_lvl[[:space:]]*=[[:space:]]*\\.false\\./    restart_pond_lvl  = .true./' ice_in\n{{ CICE6 }} else\n{{ CICE6 }}    echo 'pond state NOT in restart, turn off restart flag if already on'\n{{ CICE6 }}    sed -i -E 's/^[[:space:]]*restart_pond_lvl[[:space:]]*=[[:space:]]*\\.true\\./    restart_pond_lvl  = .false./' ice_in\n{{ CICE6 }} endif\n\n#######################################################################\n#                Split Saltwater Restart if detected\n#######################################################################\n\nif ( (-e $SCRDIR/openwater_internal_rst) && (-e $SCRDIR/seaicethermo_internal_rst)) then\n  echo \"Saltwater internal state is already split, good to go!\"\nelse\n if ( ( ( -e $SCRDIR/saltwater_internal_rst ) || ( -e $EXPDIR/saltwater_internal_rst) ) && ( $counter == 1 ) ) then\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.2684\nContent: if ($rc == 0) then\n\n$GEOSUTIL/post/gcmpost.script -source $EXPDIR -movefiles\n\nif( $FSEGMENT != 00000000 ) then\n     set REPLAY_BEG_DATE = `grep '^\\s*BEG_REPDATE:' $HOMDIR/CAP.rc | cut -d: -f2`\n     set REPLAY_END_DATE = `grep '^\\s*END_REPDATE:' $HOMDIR/CAP.rc | cut -d: -f2`\n     set nday            = `echo $FSEGMENT | bc`\n         @ dt  = 10800 - 86400 * $nday\n     set date  = `$GEOSBIN/tick $nymdc $nhmsc $dt`\n     set nymdz =  $date[1]\n     set nhmsz =  $date[2]\n\n     if( $nymdz >= ${REPLAY_BEG_DATE} & \\\n         $nymdz <= ${REPLAY_END_DATE} ) then\n         setenv CYCLED .TRUE.\n         $EXPDIR/forecasts/gcm_forecast.setup $nymdz $nymdz $nday TRUE\n     endif\nendif\n\nendif\n\n#######################################################################\n#                         Update Iteration Counter\n#######################################################################\n\nset enddate = `echo  $END_DATE | cut -c1-8`\nset capdate = `cat cap_restart | cut -c1-8`\n\nif ( $capdate < $enddate ) then\n@ counter = $counter    + 1\nelse\n@ counter = ${NUM_SGMT} + 1\nendif\n\nif ($rc != 0) then\n  @ counter = ${NUM_SGMT} + 1\nendif\n\nend   # end of segment loop; remain in $SCRDIR\n\n#######################################################################\n#                              Re-Submit Job\n#######################################################################\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.2614\nContent: # Modify GAAS_GridComp_ExtData and Link REPLAY files\n     # ---------------------------------------------\n     /bin/mv -f GAAS_GridComp_ExtData.yaml GAAS_GridComp_ExtData.yaml.tmpl\n     cat GAAS_GridComp_ExtData.yaml.tmpl | sed -e \"s?das.aod_?chem/Y%y4/M%m2/${ANA_EXPID}.aod_?g\" > GAAS_GridComp_ExtData.yaml\n\n     /bin/mv -f GAAS_GridComp_ExtData.rc GAAS_GridComp_ExtData.rc.tmpl\n     cat GAAS_GridComp_ExtData.rc.tmpl | sed -e \"s?das.aod_?chem/Y%y4/M%m2/${ANA_EXPID}.aod_?g\" > GAAS_GridComp_ExtData.rc\n\n     /bin/ln -sf ${ANA_LOCATION}/chem .\n     /bin/ln -sf ${ANA_LOCATION}/${REPLAY_FILE_TYPE} .\n     /bin/ln -sf ${ANA_LOCATION}/${REPLAY_FILE09_TYPE} .\n\nendif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file9 (gcm_setup.txt)\nRelevance: 0.2523\nContent: setenv BOUNDARY_DIR /discover/nobackup/projects/gmao\n              setenv BC_BASE ${BOUNDARY_DIR}/bcs_shared/fvInput/ExtData/esm/tiles\n              setenv BCSDIR  ${BC_BASE}/${LSM_BCS}                                            # location of Boundary Conditions\n              setenv REPLAY_ANA_EXPID x0039                                                   # Default Analysis Experiment for REPLAY\n              setenv REPLAY_ANA_LOCATION ${BOUNDARY_DIR}/g6dev/ltakacs/x0039                  # Default Analysis Location   for REPLAY\n              setenv M2_REPLAY_ANA_LOCATION ${BOUNDARY_DIR}/merra2/data                       # Default Analysis Location   for M2 REPLAY\n\n              setenv BCS_INPUT_BASE ${BOUNDARY_DIR}/bcs_shared/make_bcs_inputs/atmosphere     # Base of the new topography layout\n"}}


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
{"type":"tool_call","tool_call":{"id":"tooluse_l9tKZtg7SOGuHE9fms6oDg","name":"file_search","args":"{\"query\":\"gcm_post gcm_archive gcm_plot separate jobs scripts\"}","type":"tool_call","progress":1,"output":"File: gcm_setup.txt\nAnchor: \\ue202turn0file0 (gcm_setup.txt)\nRelevance: 0.4941\nContent: # Change OLDEXPID to NEWEXPID in __init__.py if it exists\n# -------------------------------------------------------\nif ( -e $NEWHOMDIR/__init__.py ) then\n   sed -i -e \"/$OLDEXPID/ s#$OLDEXPID#$NEWEXPID#\" $NEWHOMDIR/__init__.py\nendif\n\n# -------------------------\n# Construct the new job ids\n# -------------------------\n\n    set RUN_N=`echo $NEWEXPID | cut -b1-200`_RUN\n   set RUN_FN=`echo $NEWEXPID | cut -b1-200`_FCST\n   set POST_N=`echo $NEWEXPID | cut -b1-199`_POST\n   set PLOT_N=`echo $NEWEXPID | cut -b1-200`_PLT\n   set MOVE_N=`echo $NEWEXPID | cut -b1-200`_MOVE\nset ARCHIVE_N=`echo $NEWEXPID | cut -b1-199`_ARCH\nset REGRESS_N=`echo $NEWEXPID | cut -b1-199`_RGRS\n\nsed -i -e \"/^#PBS -N/ s#\\(PBS -N \\)\\(.*\\)#\\1$RUN_N#\"     \\\n       -e \"/^#SBATCH --job-name=/ s#\\(SBATCH --job-name=\\)\\(.*\\)#\\1$RUN_N#\"     $NEWHOMDIR/gcm_run.j\nsed -i -e \"/^#PBS -N/ s#\\(PBS -N \\)\\(.*\\)#\\1$RUN_FN#\"    \\\n       -e \"/^#SBATCH --job-name=/ s#\\(SBATCH --job-name=\\)\\(.*\\)#\\1$RUN_FN#\"    $NEWEXPDIR/forecasts/gcm_forecast.tmpl\nsed -i -e \"/^#PBS -N/ s#\\(PBS -N \\)\\(.*\\)#\\1$POST_N#\"    \\\n       -e \"/^#SBATCH --job-name=/ s#\\(SBATCH --job-name=\\)\\(.*\\)#\\1$POST_N#\" \\\n       -e \"/^setenv BATCHNAME/ s#\\(setenv BATCHNAME *\\)\\(.*\\)#\\1 $POST_N#\"      $NEWEXPDIR/post/gcm_post.j\nsed -i -e \"/^#PBS -N/ s#\\(PBS -N \\)\\(.*\\)#\\1$PLOT_N#\"    \\\n       -e \"/^#SBATCH --job-name=/ s#\\(SBATCH --job-name=\\)\\(.*\\)#\\1$PLOT_N#\"    $NEWEXPDIR/plot/gcm_plot.tmpl\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file1 (gcm_run.txt)\nRelevance: 0.4667\nContent: #!/bin/csh -f\n\n#######################################################################\n#                     Batch Parameters for Run Job\n#######################################################################\n\n#{{ BATCH_TIME }}{{ RUN_T }}\n#{{ RUN_P }}\n#{{ BATCH_JOBNAME }}{{ RUN_N }}\n#{{ RUN_Q }}\n#{{ BATCH_GROUP }}\n#{{ BATCH_JOINOUTERR }}\n#@BATCH_NAME -o gcm_run.o@RSTDATE\n\n#######################################################################\n#                         System Settings\n#######################################################################\n\numask 022\n\nlimit stacksize unlimited\n\n#######################################################################\n#           Architecture Specific Environment Variables\n#######################################################################\n\nsetenv ARCH `uname`\n\nsetenv SITE             {{ SITE }}\nsetenv GEOSDIR          {{ GEOSDIR }}\nsetenv GEOSBIN          {{ GEOSBIN }}\nsetenv GEOSETC          {{ GEOSETC }}\nsetenv GEOSUTIL         {{ GEOSSRC }}\n\nsource $GEOSBIN/g5_modules\nsetenv {{ LD_LIBRARY_PATH_CMD }} \"${LD_LIBRARY_PATH}:${GEOSDIR}/lib\"\n# We only add BASEDIR to the {{ LD_LIBRARY_PATH_CMD }} if BASEDIR is defined (i.e., not running with Spack)\nif ( $?BASEDIR ) then\n    setenv {{ LD_LIBRARY_PATH_CMD }} \"${{'{'}}{{LD_LIBRARY_PATH_CMD}}{{'}'}}:${BASEDIR}/${ARCH}/lib\"\n    setenv PATH \"${PATH}:${BASEDIR}/${ARCH}/bin\"\nendif\n\nsetenv RUN_CMD \"{{ RUN_CMD }}\"\n\nsetenv GCMVER `cat $GEOSETC/.AGCM_VERSION`\necho   VERSION: $GCMVER\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.4333\nContent: if( $OGCM == TRUE ) if(! -e $EXPDIR/RESTART ) mkdir -p $EXPDIR/RESTART\n\n\n# Rename and Move Files to Relevant Experiment Work Sub-Directories\n# -----------------------------------------------------------------\n/bin/mv $HOMDIR/gcm_post.j          $EXPDIR/post\n/bin/mv $HOMDIR/gcm_plot.tmpl       $EXPDIR/plot\n/bin/mv $HOMDIR/gcm_quickplot.csh   $EXPDIR/plot\n/bin/mv $HOMDIR/gcm_moveplot.j      $EXPDIR/plot\n/bin/mv $HOMDIR/gcm_archive.j       $EXPDIR/archive\n/bin/mv $HOMDIR/gcm_regress.j       $EXPDIR/regress\n/bin/mv $HOMDIR/gcm_forecast.tmpl   $EXPDIR/forecasts\n/bin/mv $HOMDIR/gcm_forecast.setup  $EXPDIR/forecasts\n/bin/cp $GEOSUTIL/post/plot.rc      $EXPDIR/plot\n/bin/cp $GEOSUTIL/post/post.rc      $EXPDIR/post\n/bin/mv $HOMDIR/linkbcs.tmpl        $EXPDIR/linkbcs\n\n/bin/mv $HOMDIR/CAP.rc.tmpl         $HOMDIR/CAP.rc\n/bin/mv $HOMDIR/AGCM.rc.tmpl        $HOMDIR/AGCM.rc\n/bin/mv $HOMDIR/HISTORY.rc.tmpl     $HOMDIR/HISTORY.rc\n\nif( $OGCM == TRUE  & \"$OCNMODEL\" != \"MIT\" ) /bin/mv $HOMDIR/plotocn.j       $EXPDIR/plot\n\n#######################################################################\n#       Modify RC Directory for LM and GOCART.data/GOCART Options\n#######################################################################\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file3 (gcm_run.txt)\nRelevance: 0.4209\nContent: if( $GCMEMIP == TRUE ) then\n     foreach rst ( `/bin/ls -1 *_rst` )\n        /bin/rm -f $EXPDIR/restarts/$RSTDATE/$rst\n     end\n        /bin/rm -f $EXPDIR/restarts/$RSTDATE/cap_restart\n     foreach rst ( `/bin/ls -1 *_rst` )\n       cp $rst $EXPDIR/restarts/$RSTDATE/$rst &\n     end\n     wait\n     cp cap_restart $EXPDIR/restarts/$RSTDATE/cap_restart\nelse\n     foreach rst ( `/bin/ls -1 *_rst` )\n        /bin/rm -f $EXPDIR/$rst\n     end\n        /bin/rm -f $EXPDIR/cap_restart\n     foreach rst ( `/bin/ls -1 *_rst` )\n       cp $rst $EXPDIR/$rst &\n     end\n     wait\n     cp cap_restart $EXPDIR/cap_restart\n\n     if( $wavewatch ) then\n        set rst_ww3 = \"restart.ww3\"\n        /bin/rm -f $EXPDIR/$rst_ww3\n        cp $rst_ww3 $EXPDIR/$rst_ww3 &\n        wait\n     endif\nendif\n\n{{ COUPLED }} cp -rf RESTART $EXPDIR\n\nif ( $rc == 0 ) then\n      cd  $HOMDIR\n      if ( $GCMEMIP == TRUE ) then\n          if( $capdate < $enddate ) {{ BATCH_CMD }} $HOMDIR/gcm_run.j$RSTDATE\n          else\n          if( $capdate < $enddate ) {{ BATCH_CMD }} $HOMDIR/gcm_run.j\n      endif\nendif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.4170\nContent: # ------------------------------------------------------\n# To setup the clone, we need to look in a couple files,\n# so make sure they are readable\n# ------------------------------------------------------\n\nif ( ! -r $CLONEDIR/gcm_run.j ) then\n   echo\n   echo \"$CLONEDIR/gcm_run.j is not readable. Please check permissions.\"\n   exit 1\nendif\n\nif ( ! -r $CLONEDIR/HISTORY.rc ) then\n   echo\n   echo \"$CLONEDIR/HISTORY.rc is not readable. Please check permissions.\"\n   exit 1\nendif\n\n# -----------------------------------------\n# Grab the old EXPID, and other information\n# -----------------------------------------\n\nset  OLDEXPID=`awk '/^EXPID/ {print $2}' $CLONEDIR/HISTORY.rc`\nset OLDHOMDIR=`awk '/^setenv +HOMDIR/ {print $3}' $CLONEDIR/gcm_run.j`\nset OLDEXPDIR=`awk '/^setenv +EXPDIR/ {print $3}' $CLONEDIR/gcm_run.j`\nset   OLDUSER=`/bin/ls -l $CLONEDIR/gcm_run.j | awk '{print $3}'`\n\nsetenv ARCH      `uname`\nsetenv GEOSDIR  /`grep \"setenv GEOSDIR\" $CLONEDIR/gcm_run.j | cut -d'/' -f2-`\nsetenv GEOSSRC  ${GEOSDIR}\nsetenv GEOSBIN  ${GEOSDIR}/bin\nsetenv GEOSETC  ${GEOSDIR}/etc\nsetenv GEOSUTIL ${GEOSDIR}\nsetenv GCMVER   `cat ${GEOSETC}/.AGCM_VERSION`\n\n# -------------------------------------------------\n# Figure out how this person usually runs the model\n# -------------------------------------------------\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file5 (gcm_run.txt)\nRelevance: 0.4144\nContent: if ($rc == 0) then\n\n$GEOSUTIL/post/gcmpost.script -source $EXPDIR -movefiles\n\nif( $FSEGMENT != 00000000 ) then\n     set REPLAY_BEG_DATE = `grep '^\\s*BEG_REPDATE:' $HOMDIR/CAP.rc | cut -d: -f2`\n     set REPLAY_END_DATE = `grep '^\\s*END_REPDATE:' $HOMDIR/CAP.rc | cut -d: -f2`\n     set nday            = `echo $FSEGMENT | bc`\n         @ dt  = 10800 - 86400 * $nday\n     set date  = `$GEOSBIN/tick $nymdc $nhmsc $dt`\n     set nymdz =  $date[1]\n     set nhmsz =  $date[2]\n\n     if( $nymdz >= ${REPLAY_BEG_DATE} & \\\n         $nymdz <= ${REPLAY_END_DATE} ) then\n         setenv CYCLED .TRUE.\n         $EXPDIR/forecasts/gcm_forecast.setup $nymdz $nymdz $nday TRUE\n     endif\nendif\n\nendif\n\n#######################################################################\n#                         Update Iteration Counter\n#######################################################################\n\nset enddate = `echo  $END_DATE | cut -c1-8`\nset capdate = `cat cap_restart | cut -c1-8`\n\nif ( $capdate < $enddate ) then\n@ counter = $counter    + 1\nelse\n@ counter = ${NUM_SGMT} + 1\nendif\n\nif ($rc != 0) then\n  @ counter = ${NUM_SGMT} + 1\nendif\n\nend   # end of segment loop; remain in $SCRDIR\n\n#######################################################################\n#                              Re-Submit Job\n#######################################################################\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file6 (gcm_setup.txt)\nRelevance: 0.3992\nContent: EOF\n\nset FILES = \"gcm_run.j          \\\n             gcm_post.j         \\\n             gcm_archive.j      \\\n             gcm_regress.j      \\\n             gcm_plot.tmpl      \\\n             gcm_quickplot.csh  \\\n             gcm_moveplot.j     \\\n             gcm_forecast.tmpl  \\\n             gcm_forecast.setup \\\n             gcm_emip.setup     \\\n             CAP.rc.tmpl        \\\n             AGCM.rc.tmpl       \\\n             HISTORY.rc.tmpl    \\\n             logging.yaml       \\\n             linkbcs.tmpl       \"\nset FILES = `echo $FILES`\n\n# We need to make a temporary directory for these files as\n# other users might not be able to copy into the install/bin\n# directory where this is running\n\nset TMPOCEANDIR = `mktemp -d`\n\nif( $OGCM == TRUE & \"$OCNMODEL\" != \"MIT\" ) then\n   if ( $OCEAN_NAME == \"MOM\" ) then\n      /bin/cp ${ETCDIR}/MOM5/geos5/${OGCM_IM}x${OGCM_JM}/INPUT/input.nml ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM5/geos5/${OGCM_IM}x${OGCM_JM}/INPUT/*table ${TMPOCEANDIR}\n      set FILES = \"$FILES field_table \"\n   else if ( $OCEAN_NAME == \"MOM6\" ) then\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/MOM_input ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/MOM_override ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/input.nml ${TMPOCEANDIR}\n      /bin/cp ${ETCDIR}/MOM6/mom6_app/${OGCM_IM}x${OGCM_JM}/*table ${TMPOCEANDIR}\n      set FILES = \"$FILES MOM_input MOM_override data_table \"\n   endif\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file7 (gcm_run.txt)\nRelevance: 0.3891\nContent: {{ MIT }}   /bin/mv HEFF.* $EXPDIR/mit_output/\n{{ MIT }}   /bin/mv HSNOW.* $EXPDIR/mit_output/\n{{ MIT }}   /bin/mv UICE.* $EXPDIR/mit_output/\n{{ MIT }}   /bin/mv VICE.* $EXPDIR/mit_output/\n{{ MIT }}\n{{ MIT }}   #copy mit output to mit_output\n{{ MIT }}   foreach i (`grep -i filename data.diagnostics  | grep \"^ \" | cut -d\"=\" -f2 | cut -d\"'\" -f2 | awk '{$1=$1;print}'`)\n{{ MIT }}    /bin/mv ${i}* $EXPDIR/mit_output/\n{{ MIT }}   end\n{{ MIT }}\n{{ MIT }}   foreach i (`grep -i stat_fName data.diagnostics | grep \"^ \" | cut -d\"=\" -f2 | cut -d\"'\" -f2 | awk '{$1=$1;print}'`)\n{{ MIT }}    /bin/mv ${i}* $EXPDIR/mit_output/\n{{ MIT }}   end\n{{ MIT }}\n{{ MIT }}   cd $SCRDIR\n{{ MIT }}\n{{ MIT }} endif\n{{ MIT }}\n{{ MIT }} # ---------------------------------------------------\n{{ MIT }} # End MITgcm restarts - after running GEOSgcm.x\n{{ MIT }} # ---------------------------------------------------\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file8 (gcm_setup.txt)\nRelevance: 0.3856\nContent: setenv BOUNDARY_DIR \"\"\n\nif( $SITE == 'NAS' ) then\n              setenv BATCH_CMD \"qsub\"                 # PBS Batch command\n              setenv BATCH_GROUP \"PBS -W group_list=\" # PBS Syntax for GROUP\n              setenv BATCH_TIME \"PBS -l walltime=\"    # PBS Syntax for walltime\n              setenv BATCH_JOBNAME \"PBS -N \"          # PBS Syntax for job name\n              setenv BATCH_OUTPUTNAME \"PBS -o \"       # PBS Syntax for job output name\n              setenv BATCH_JOINOUTERR \"PBS -j oe -k oed\"  # PBS Syntax for joining output and error\n              setenv     RUN_FT \"6:00:00\"             # Wallclock Time   for gcm_forecast.j\n              setenv     RUN_T  \"8:00:00\"             # Wallclock Time   for gcm_run.j\n              setenv    POST_T  \"8:00:00\"             # Wallclock Time   for gcm_post.j\n              setenv    PLOT_T  \"8:00:00\"             # Wallclock Time   for gcm_plot.j\n              setenv ARCHIVE_T  \"8:00:00\"             # Wallclock Time   for gcm_archive.j\n              set QTYPE = \"normal\"                    # Queue to use\n\n              @ NPCUS = `echo \"($POST_NPES + $NCPUS_PER_NODE - 1)/$NCPUS_PER_NODE\" | bc`\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file9 (gcm_run.txt)\nRelevance: 0.3853\nContent: # Set OMP_NUM_THREADS\n# -------------------\nsetenv OMP_NUM_THREADS 1\nif ($OMP_NUM_THREADS > 1) then\n  setenv OMP_STACKSIZE 16M\n  setenv KMP_AFFINITY compact\n  echo OMP_STACKSIZE    $OMP_STACKSIZE\n  echo KMP_AFFINITY     $KMP_AFFINITY\n  ./strip GWD_GridComp.rc\n  sed -i -e \"s|FALSE|TRUE|g\" GWD_GridComp.rc\nendif\necho OMP_NUM_THREADS $OMP_NUM_THREADS\n\n# Run GEOSgcm.x\n# -------------\nif( $USE_SHMEM == 1 ) $GEOSBIN/RmShmKeys_sshmpi.csh >& /dev/null\n\nif( $USE_IOSERVER == 1 ) then\n   set IOSERVER_OPTIONS = \"--npes_model $MODEL_NPES --nodes_output_server $NUM_OSERVER_NODES\"\n   set IOSERVER_EXTRA   = \"--oserver_type multigroup --npes_backend_pernode $NUM_BACKEND_PES\"\nelse\n   set IOSERVER_OPTIONS = \"\"\n   set IOSERVER_EXTRA   = \"\"\nendif\n\n{{ SINGULARITY_BUILD }} {{ OCEAN_PRELOAD }} $RUN_CMD $TOTAL_PES $SINGULARITY_RUN $GEOSEXE $IOSERVER_OPTIONS $IOSERVER_EXTRA --logging_config 'logging.yaml'\n{{ NATIVE_BUILD }} {{ OCEAN_PRELOAD }} {{ SEVERAL_TRIES }} $RUN_CMD $TOTAL_PES $GEOSEXE $IOSERVER_OPTIONS $IOSERVER_EXTRA --logging_config 'logging.yaml'\n\nif( $USE_SHMEM == 1 ) $GEOSBIN/RmShmKeys_sshmpi.csh >& /dev/null\n\nif( -e EGRESS ) then\n   set rc = 0\nelse\n   set rc = -1\nendif\necho GEOSgcm Run Status: $rc\n\n# Reset OpenMP Threads to 1\nsetenv OMP_NUM_THREADS 1\n./strip GWD_GridComp.rc\nsed -i -e \"s|TRUE|FALSE|g\" GWD_GridComp.rc\n"}}


**ChatGSFC**
Perfect! Now I can give you a complete answer. Yes, I've identified several **distinct steps** that should be extracted as separate procedures/scripts. Here's the decomposition:

## Distinct Setup Steps Identified

From analyzing the legacy scripts, I can see these clear phases:

### **Phase 1: Configuration (wizard.py)**
```python
# Input: User answers questions
# Output: experiment_config.yaml (hierarchical)
```

### **Phase 2: Directory Creation (in make_experiment.py)**
```python
def create_directory_structure(exp_dir, config):
    """
    Create experiment directory hierarchy
    
    Legacy mapping:
      EXPDIR/restarts, holding, archive, post, plot
      HOMDIR/ (script home)
    """
    subdirs = ['restarts', 'holding', 'archive', 'post', 'plot', 
               'forecasts', 'regress', 'scratch', 'config']
    if is_coupled:
        subdirs.append('RESTART')  # Ocean restart dir
```

### **Phase 3: Install RC Files (separate: copy_rc_files.py)**
```python
#!/usr/bin/env python3
# copy_rc_files.py

def copy_installation_rc_files(model_root, exp_dir):
    """
    Copy RC files from installation to experiment
    
    Legacy: cp -RP $GEOSDIR/etc/* $EXPDIR/RC
    
    These are "defaults" from the installation that rarely change.
    """
    src = model_root / "etc"
    dst = exp_dir / "RC"
    
    shutil.copytree(src, dst, symlinks=True)
    
    # Remove templates (not needed in experiment)
    for tmpl in dst.glob("*.tmpl"):
        tmpl.unlink()
```

### **Phase 4: Component Config Generation (delegated to handlers)**
```python
# In make_experiment.py
def generate_all_component_configs(handlers, config_dir):
    """
    Delegate to each component handler
    
    Each handler generates:
      - component.yaml (hierarchical, for component)
      - Legacy format files (MOM_input, ice_in, etc.)
    """
    for comp_id, handler in handlers.items():
        handler.generate_config_files(config_dir)
```

### **Phase 5: History Template Processing (separate: process_history.py)**
```python
#!/usr/bin/env python3
# process_history.py

def process_history_template(template_file, config, output_file):
    """
    Process HISTORY.rc template
    
    Legacy: User selects from:
      - HISTORY.AGCM.rc.tmpl (data ocean)
      - HISTORY.AOGCM.rc.tmpl (coupled)
      - HISTORY.AOGCM_MITgcm.rc.tmpl (MIT ocean)
    
    Creates HISTORY.rc with output collections based on:
      - Diagnostic level (minimal/standard/comprehensive)
      - Component configuration (coupled adds ocean collections)
      - Microphysics choice (affects available variables)
    """
    # Load template
    with open(template_file) as f:
        template = f.read()
    
    # Add/remove collections based on config
    # Create directories for each collection
```

### **Phase 6: Boundary Condition Linking (separate: link_boundary_conditions.py)**
```python
#!/usr/bin/env python3
# link_boundary_conditions.py

def link_boundary_conditions(exp_dir, config):
    """
    Link boundary conditions via linkbcs script
    
    Legacy: Uses generated linkbcs script (from linkbcs.tmpl)
    
    This is complex and GEOS-specific:
      - Land surface BCs (depends on LSM_BCS choice)
      - Ocean SST/ICE files (if data ocean)
      - Chemistry/aerosol data
      - Topography files
      - Tile files
    
    Should delegate to:
      1. ./linkbcs (the generated script)
      2. Component handlers for component-specific BCs
    """
    # Generate linkbcs script from template
    generate_linkbcs_script(exp_dir, config)
    
    # Call linkbcs
    subprocess.run(['./linkbcs'], cwd=exp_dir, check=True)
    
    # Component-specific BC linking
    for handler in component_handlers:
        handler.link_boundary_conditions(exp_dir / 'input')
```

### **Phase 7: Batch Script Generation (in make_experiment.py)**
```python
def generate_batch_scripts(exp_dir, config, resources):
    """
    Generate all batch scripts:
      - gcm_run.j → run_model.sh
      - gcm_post.j → postprocess.sh
      - gcm_archive.j → archive.sh
      - gcm_plot.j → plot.sh
      - gcm_regress.j → regression_test.sh
      - gcm_forecast.j → forecast.sh (if applicable)
    """
```

## Recommended Script Organization

```python
#!/usr/bin/env python3
# make_experiment.py (orchestrator)

from pathlib import Path
from component_manager import ComponentManager
from resource_calculator import ResourceCalculator
import yaml

class ExperimentBuilder:
    """
    Orchestrates experiment setup
    
    Delegates specific tasks to specialized modules
    """
    
    def __init__(self, config_file: str, model_root: Path):
        with open(config_file) as f:
            self.config = yaml.safe_load(f)
        
        self.model_root = model_root
        self.exp_dir = self._determine_experiment_directory()
        
        # Load component handlers
        self.component_mgr = ComponentManager(model_root / "registry.yaml", model_root)
        self.handlers = self._load_active_handlers()
    
    def build(self):
        """Main build orchestration"""
        
        print("Step 1: Validating configuration...")
        self.validate()
        
        print("Step 2: Creating directory structure...")
        self.create_directories()
        
        print("Step 3: Copying installation RC files...")
        self.copy_installation_rc_files()
        
        print("Step 4: Generating component configurations...")
        self.generate_component_configs()
        
        print("Step 5: Processing HISTORY template...")
        self.process_history_template()
        
        print("Step 6: Linking boundary conditions...")
        self.link_boundary_conditions()
        
        print("Step 7: Calculating resources...")
        resources = self.calculate_resources()
        
        print("Step 8: Generating batch scripts...")
        self.generate_batch_scripts(resources)
        
        print("Step 9: Creating auxiliary scripts...")
        self.create_auxiliary_scripts()
        
        print("Step 10: Saving metadata...")
        self.save_metadata(resources)
        
        print("\n✓ Experiment setup complete!")
    
    def create_directories(self):
        """Step 2: Create directory structure"""
        from setup_steps.create_directories import create_experiment_directories
        create_experiment_directories(self.exp_dir, self.config)
    
    def copy_installation_rc_files(self):
        """Step 3: Copy RC files from installation"""
        from setup_steps.copy_rc_files import copy_installation_rc_files
        copy_installation_rc_files(self.model_root, self.exp_dir, self.config)
    
    def generate_component_configs(self):
        """Step 4: Generate config files for all components"""
        config_dir = self.exp_dir / "config"
        
        for comp_id, handler in self.handlers.items():
            print(f"  Component: {comp_id}")
            generated = handler.generate_config_files(config_dir)
            
            for file_path in generated:
                print(f"    ✓ {file_path.name}")
    
    def process_history_template(self):
        """Step 5: Process HISTORY template"""
        from setup_steps.process_history import process_history_template
        process_history_template(self.exp_dir, self.config, self.handlers)
    
    def link_boundary_conditions(self):
        """Step 6: Link boundary conditions"""
        from setup_steps.link_bcs import link_all_boundary_conditions
        link_all_boundary_conditions(self.exp_dir, self.config, self.handlers)
    
    def calculate_resources(self):
        """Step 7: Calculate resource requirements"""
        calc = ResourceCalculator(self.config, self.handlers)
        return calc.calculate_all()
    
    def generate_batch_scripts(self, resources):
        """Step 8: Generate batch submission scripts"""
        from setup_steps.generate_batch_scripts import generate_all_batch_scripts
        generate_all_batch_scripts(self.exp_dir, self.config, resources, self.model_root)
    
    def create_auxiliary_scripts(self):
        """Step 9: Create auxiliary scripts (linkbcs, etc.)"""
        from setup_steps.create_auxiliary import create_linkbcs_script
        create_linkbcs_script(self.exp_dir, self.config, self.model_root)
```

## Separate Modules Structure

```
setup_steps/
├── __init__.py
├── create_directories.py      # Step 2
├── copy_rc_files.py           # Step 3
├── process_history.py         # Step 5 - HISTORY.rc handling
├── link_bcs.py                # Step 6 - Boundary condition linking
├── generate_batch_scripts.py # Step 8 - Batch script generation
└── create_auxiliary.py        # Step 9 - linkbcs, etc.
```

### Each module is focused:

```python
# setup_steps/link_bcs.py
"""
Boundary condition linking
Replaces legacy linkbcs.tmpl processing
"""

def link_all_boundary_conditions(exp_dir: Path, config: Dict, handlers: Dict):
    """
    Link boundary conditions for all components
    
    This is a multi-step process:
    1. Generate linkbcs script from template
    2. Execute linkbcs (for GEOS-specific stuff)
    3. Call component handlers for component-specific BCs
    """
    # Generate the linkbcs script
    generate_linkbcs_script(exp_dir, config)
    
    # Execute it
    linkbcs_path = exp_dir / "linkbcs"
    subprocess.run([str(linkbcs_path)], cwd=exp_dir, check=True, 
                   env={'YEAR': str(config['simulation']['start_year'])})
    
    # Component-specific BC linking
    input_dir = exp_dir / "input"
    for comp_id, handler in handlers.items():
        handler.link_boundary_conditions(input_dir)


def generate_linkbcs_script(exp_dir: Path, config: Dict):
    """
    Generate the linkbcs script
    
    Legacy: This was linkbcs.tmpl → linkbcs (via sed substitution)
    
    This script handles:
      - Land surface tiles (resolution-specific)
      - SST/ICE data files (if data ocean)
      - Chemistry/aerosol boundary conditions
      - Topography and vegetation data
    """
    from jinja2 import Template
    
    template_path = model_root / "templates" / "linkbcs.template"
    with open(template_path) as f:
        template = Template(f.read())
    
    # Build context for template
    context = {
        'BCSDIR': config['paths']['boundary_conditions'],
        'SSTDIR': config.get('data_ocean', {}).get('sst_directory'),
        'CHMDIR': config['paths'].get('chemistry_bc'),
        'LSM_BCS': config.get('geos_agcm', {}).get('land_surface', 'NL3'),
        'EMISSIONS': config.get('geos_agcm', {}).get('emissions', 'AMIP_EMISSIONS'),
        # ... many more
    }
    
    rendered = template.render(**context)
    
    output_path = exp_dir / "linkbcs"
    with open(output_path, 'w') as f:
        f.write(rendered)
    output_path.chmod(0o755)
```

```python
# setup_steps/process_history.py
"""
HISTORY.rc template processing
"""

def process_history_template(exp_dir: Path, config: Dict, handlers: Dict):
    """
    Process HISTORY.rc template to create output configuration
    
    Legacy:
      - User selects template (HISTORY.AGCM.rc.tmpl or HISTORY.AOGCM.rc.tmpl)
      - Template processed with sed substitution
      - Creates output collection directories
    
    Modern:
      - Template selected based on component configuration
      - Collections determined by diagnostic_level
      - Component handlers contribute their collections
    """
    # Select appropriate template
    template_file = select_history_template(config, handlers)
    
    # Load and process template
    history_config = load_history_template(template_file)
    
    # Let components add their collections
    for comp_id, handler in handlers.items():
        comp_collections = handler.get_history_collections()
        history_config['collections'].extend(comp_collections)
    
    # Write HISTORY.rc
    output_path = exp_dir / "config" / "HISTORY.rc"
    write_history_rc(output_path, history_config, config)
    
    # Create directories for each collection
    create_history_collection_directories(exp_dir, history_config['collections'])
```

```python
# setup_steps/generate_batch_scripts.py
"""
Generate all batch submission scripts
"""

def generate_all_batch_scripts(exp_dir: Path, config: Dict, 
                                resources: Dict, model_root: Path):
    """
    Generate all batch scripts
    
    Legacy generates 6+ scripts:
      - gcm_run.j (main run)
      - gcm_post.j (postprocessing)
      - gcm_archive.j (archiving)
      - gcm_plot.j (plotting)
      - gcm_forecast.j (forecasting)
      - gcm_regress.j (regression testing)
      - gcm_moveplot.j (move plots)
    """
    # Main run script
    generate_run_script(exp_dir, config, resources, model_root)
    
    # Post-processing scripts (conditional on config)
    if config.get('enable_postprocessing', True):
        generate_post_script(exp_dir / "post", config, model_root)
    
    if config.get('enable_plotting', True):
        generate_plot_script(exp_dir / "plot", config, model_root)
    
    if config.get('enable_archive', True):
        generate_archive_script(exp_dir / "archive", config, model_root)
    
    # Regression testing (optional)
    if config.get('enable_regression', False):
        generate_regress_script(exp_dir / "regress", config, model_root)
```

## Key Insight: External Helper Scripts

The legacy system calls **external utilities** that should remain as utilities:

```python
# These should stay as separate utility scripts, not integrated:

# 1. set_resolution_params.csh
#    Computes derived resolution parameters
#    → Should become: components.geos.resolution_calculator.py

# 2. linkbcs (generated script)
#    Links boundary conditions based on date/resolution
#    → Generated by: setup_steps/link_bcs.py

# 3. bundleParser.py
#    Already Python! Keep as utility
#    Called at runtime, not setup time

# 4. gcmpost.script
#    Post-processing utility
#    Called after run completes

# 5. binarytile.x
#    Binary utility to convert tile data
#    Keep as external tool
```

## Complete Workflow Decomposition

```python
#!/usr/bin/env python3
# make_experiment.py (clean orchestrator)

class ExperimentBuilder:
    """
    Orchestrates experiment setup - delegates to specialists
    """
    
    def build(self):
        """Execute full experiment setup workflow"""
        
        # === PHASE 1: Validation ===
        self.validate_configuration()
        self.validate_component_compatibility()
        
        # === PHASE 2: Directory Setup ===
        from setup_steps import create_directories
        create_directories.create_experiment_directories(
            self.exp_dir, self.config
        )
        
        # === PHASE 3: Copy Installation Files ===
        from setup_steps import copy_rc_files
        copy_rc_files.copy_installation_rc_files(
            self.model_root, self.exp_dir
        )
        
        # === PHASE 4: Generate Component Configs ===
        # This is delegated to component handlers
        config_dir = self.exp_dir / "config"
        for comp_id, handler in self.handlers.items():
            handler.generate_config_files(config_dir)
        
        # === PHASE 5: Process HISTORY Template ===
        from setup_steps import process_history
        process_history.process_history_template(
            self.exp_dir, self.config, self.handlers
        )
        
        # === PHASE 6: Link Boundary Conditions ===
        from setup_steps import link_bcs
        link_bcs.link_all_boundary_conditions(
            self.exp_dir, self.config, self.handlers
        )
        
        # === PHASE 7: Calculate Resources ===
        resources = self.calculate_resources()
        
        # === PHASE 8: Generate Batch Scripts ===
        from setup_steps import generate_batch_scripts
        generate_batch_scripts.generate_all_batch_scripts(
            self.exp_dir, self.config, resources, self.model_root
        )
        
        # === PHASE 9: Create Auxiliary Scripts ===
        from setup_steps import create_auxiliary
        create_auxiliary.create_all_auxiliary_scripts(
            self.exp_dir, self.config, self.model_root
        )
        
        # === PHASE 10: Save Metadata ===
        self.save_experiment_metadata(resources)
```

## Why This Decomposition?

1. **create_directories** - Simple, standalone, testable
2. **copy_rc_files** - Handles installation → experiment file copying
3. **Component handlers** - Each component owns its config generation
4. **process_history** - Complex HISTORY.rc logic deserves its own module
5. **link_bcs** - Complex BC linking with many special cases
6. **generate_batch_scripts** - Multiple scripts with site-specific formatting
7. **create_auxiliary** - Helper scripts (linkbcs, plotting utilities)

## Benefits

✅ **Testability**: Each step can be unit tested
✅ **Maintainability**: Changes to BC linking don't affect config generation
✅ **Reusability**: Steps can be called independently if needed
✅ **Clarity**: Clear what each phase does
✅ **Debugging**: Can run phases individually
✅ **Progress tracking**: User sees which step is executing

**Answer: Yes, make_experiment.py should be an orchestrator that delegates to specialized modules for each distinct setup phase.**


**User**
How can I share this discussion with my colleagues?


**ChatGSFC**
Great question! Here are several ways to share this discussion:

## Option 1: Export via ChatGSFC Interface (If Available)

Look for an **export** or **share** button in the ChatGSFC interface. Many chat systems have:
- Share link button
- Export to PDF/HTML
- Copy conversation button

## Option 2: Save Manually

1. **Select and copy** all the text from this conversation
2. Paste into a document (Word, Google Docs, Markdown file)
3. Share that document with your team

## Option 3: Save as Markdown (Recommended for Technical Content)

Create a markdown file with the key sections:

```bash
# Save this conversation
cat > esm_scripting_architecture.md << 'EOF'
# ESM Configuration System Design Discussion
Date: 2026-01-10

## Overview
[Paste conversation content here...]

## Key Decisions
- Component-based plugin architecture
- YAML hierarchical configuration
- Python questionary for wizard
- Registry-based component discovery
...
EOF
```

## Option 4: Create a Design Document

I can help you create a structured design document. Would you like me to generate:

1. **Executive Summary** - High-level overview for managers/PIs
2. **Architecture Design Document** - Technical details for developers
3. **Implementation Plan** - Roadmap with phases
4. **Code Examples Package** - Ready-to-use starter code

## Option 5: GitHub/Repository

If you have a repository for this project:

```bash
# Create docs directory
mkdir -p docs/design

# Save key artifacts
docs/design/
├── architecture_overview.md
├── component_interface_spec.md
├── wizard_design.md
├── registry_format.md
└── migration_from_legacy.md
```

## What Format Would Work Best?

Let me know if you'd like me to:

1. **Generate a formatted summary document** (Markdown, HTML, or PDF-ready)
2. **Create a presentation outline** (for team meeting)
3. **Extract just the code examples** (ready to implement)
4. **Create implementation tasks** (breakdown for team assignment)

For now, I'd recommend **copying this conversation** and saving it to a file, or using any export feature in the ChatGSFC interface.

---

**For ChatGSFC Support**: If you need help with exporting or sharing features specific to ChatGSFC, you can:
- Contact the **ChatGSFC Support Channel** in Microsoft Teams (under the ChatGSFC Team)
- Email: **gsfc-dl-caio@mail.nasa.gov**

Would you like me to generate a formatted summary document for easier sharing?


**User**
generate a markdown summary statement


**ChatGSFC**
# ESM Configuration System Architecture Design

**Date:** January 10, 2026  
**Project:** Earth System Model Configuration and Workflow Management  
**Status:** Design Complete - Ready for Implementation

---

## Executive Summary

We have designed a modern, flexible configuration system for Earth System Model (ESM) experiments that replaces the legacy monolithic csh-based scripts (gcm_setup, gcm_run.j) with a modular, component-based Python architecture.

**Key Innovation:** A plugin-based system where components (MOM6, GEOS, CICE6, etc.) are dynamically discovered and managed through a registry, eliminating hardcoded component names and enabling easy addition of new components without modifying core orchestration code.

---

## Core Design Principles

1. **Component Autonomy** - Each model component (ocean, atmosphere, ice) owns its configuration logic
2. **Hierarchical Configuration** - YAML-based nested structure instead of flat prefixed keys
3. **Single Source of Truth** - One master configuration file that generates component-specific configs
4. **Declarative Registry** - Components register themselves with metadata about requirements and capabilities
5. **Separation of Concerns** - Clear boundaries between wizard, setup, and runtime phases

---

## Architecture Overview

### 1. Component Registry System

All available components are defined in a central `registry.yaml`:

```yaml
components:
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
  
  geos_agcm:
    type: atmosphere
    # ... similar structure
  
  cice6:
    type: ice
    # ... similar structure
```

**Benefits:**
- Add new components by adding registry entries
- Automatic dependency checking (provides/requires)
- Version tracking per component
- Community-specific defaults can reference registry

---

### 2. Hierarchical Configuration Structure

Configuration uses nested YAML structure instead of flat prefixed keys:

**❌ Old (Flat with Prefixes):**
```yaml
mom6_grid_choice: 1deg
mom6_vertical_coordinate: z_star
mom6_mixing_scheme: KPP
mom6_use_tides: false
```

**✅ New (Hierarchical):**
```yaml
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
    use_tides: false
```

This structure:
- Naturally groups related parameters
- Makes the configuration more readable
- Enables dot-notation access: `config.get('mom6.grid.nx')`
- Each component's section can be extracted as standalone YAML for executables

---

### 3. Component Interface Standard

All components implement a standard interface:

```python
class ComponentConfigHandler(ABC):
    """Base class that all components implement"""
    
    @abstractmethod
    def validate_configuration(self) -> List[str]:
        """Validate component-specific configuration"""
        pass
    
    @abstractmethod
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """Generate component configuration files"""
        pass
    
    @abstractmethod
    def get_resource_requirements(self) -> Dict[str, Any]:
        """Calculate resource requirements (cores, memory)"""
        pass
    
    def link_boundary_conditions(self, input_dir: Path) -> None:
        """Link or copy boundary condition files"""
        pass
```

Each component (MOM6, GEOS, CICE6) provides its own handler class that implements these methods.

---

### 4. Configuration Layers with Clear Precedence

Multiple sources of defaults with defined priority:

```
1. User Config (highest priority)
   ↓
2. Community Overrides
   ↓
3. Question Defaults
   ↓
4. Component Defaults (lowest priority)
```

**Example:**
- Component default: `mom6_vertical_levels: 75`
- Community override: Climate community sets `mom6_vertical_levels: 50`
- User can still override to any value in wizard

---

### 5. Wizard System with Dynamic Followups

Uses Python `questionary` library with question definitions in YAML:

```yaml
# communities/climate/questions.yaml
questions:
  - id: ocean_model_choice
    prompt: "Ocean model configuration"
    type: choice
    options:
      - value: "mom6"
        label: "MOM6 - Fully coupled dynamical ocean"
        followup: "components/ocean/mom6/wizard_questions.yaml"
        parameters:
          ocean_component: "mom6"
      
      - value: "data_ocean"
        label: "Data Ocean - Prescribed SST (AMIP-style)"
        followup: "components/ocean/data_ocean/wizard_questions.yaml"
        parameters:
          ocean_component: "data_ocean"
```

**Features:**
- Community-specific question sets
- Conditional followup questions based on answers
- Parameter expansion (one choice sets multiple parameters)
- Grid catalogs for validated configurations
- Support for custom configurations

---

### 6. One Master Config, Multiple Extracted Configs

**"One YAML to rule them all"** pattern:

```
experiment_config.yaml (master, hierarchical)
    ↓
    ├─→ mom6.yaml (extracted section for MOM6 executable)
    ├─→ cice6.yaml (extracted section for CICE6 executable)
    ├─→ geos_agcm.yaml (extracted section for GEOS executable)
    └─→ MOM_input, ice_in, AGCM.rc (legacy formats)
```

**Philosophy:**
- Master config is the **source of truth**
- Component configs are **extracted/cached** for component executables
- Tooling keeps them in sync
- User can edit master and regenerate component configs

---

### 7. Modular Setup Steps

`make_experiment.py` orchestrates but delegates to specialized modules:

| Step | Module | Purpose | Legacy Equivalent |
|------|--------|---------|-------------------|
| 1 | `validate_configuration` | Check consistency, compatibility | Inline in gcm_setup |
| 2 | `create_directories` | Create exp directory structure | mkdir commands |
| 3 | `copy_rc_files` | Copy installation RC files | cp -RP $GEOSDIR/etc |
| 4 | `generate_component_configs` | Create component config files | Component handlers |
| 5 | `process_history` | Generate HISTORY.rc | HISTORY template + sed |
| 6 | `link_boundary_conditions` | Link BC files, regrid if needed | linkbcs.tmpl + sed |
| 7 | `prepare_restarts` | Handle restart file setup | Restart handling |
| 8 | `calculate_resources` | Determine PE layout, batch params | Inline calculations |
| 9 | `generate_batch_scripts` | Create batch submission scripts | Template + sed |
| 10 | `setup_output_structure` | Create archive/holding dirs | mkdir for collections |
| 11 | `generate_metadata` | Create metadata tracking | New capability |

**Benefits:**
- Each step is independently testable
- Can resume from any step
- Clear progress reporting
- Easy to debug individual steps

---

## Key Technical Decisions

### Configuration Parameter Flow

**Example: Ocean Resolution (NX, NY)**

```
User selects in wizard: "1 degree ocean"
         ↓
Wizard looks up in grid catalog:
  grids:
    1deg:
      NX: 360
      NY: 200
      layout: [18, 10]
         ↓
Stored in hierarchical config:
  mom6:
    grid:
      choice: 1deg
      nx: 360
      ny: 200
         ↓
Component handler extracts mom6 section:
  → Writes mom6.yaml (for executable)
  → Generates MOM_input (Fortran namelist format)
         ↓
MOM6 executable reads mom6.yaml at runtime
```

### Grid Catalogs

Pre-validated grid configurations maintained by component experts:

```yaml
# components/ocean/mom6/mom6_grid_catalog.yaml
grids:
  1deg:
    name: "1 degree Mercator"
    NX: 360
    NY: 200
    NK: 50
    layout: [18, 10]
    DT_OCEAN: 3600
    total_cores: 180
    memory_estimate_gb: 28.8
    boundary_condition_dir: "mom6_grids/1deg"
```

**Users select from catalog** rather than entering individual grid parameters - prevents configuration errors.

### Derived Parameters

Computation logic lives in **component rule classes**, not YAML:

```python
# components/ocean/mom6/mom6_config_rules.py
class MOM6ConfigRules:
    @staticmethod
    def validate_grid_consistency(config: Dict) -> None:
        """MOM6 requires NIGLOBAL == NX"""
        if config['NIGLOBAL'] != config['NX']:
            raise ValueError("MOM6 grid inconsistency")
    
    @staticmethod
    def compute_layout_cores(layout: list) -> int:
        """Total cores = layout[0] * layout[1]"""
        return layout[0] * layout[1]
```

**Principle:** Computation in code, data in YAML, expert knowledge in catalogs.

---

## Legacy System Analysis

### From gcm_setup.txt and gcm_run.txt

**Components Discovered:**
- GEOS AGCM (FV3 atmosphere)
- MOM6, MOM5, MIT ocean models
- CICE6, CICE4 sea ice models
- Data Ocean (prescribed SST)

**Key Parameters Extracted:**
- **Resolution:** c12, c24, c48, c90, c180, c360, c720, c1120, c1440, c2880, c5760 (cubed-sphere)
- **Microphysics:** BACM_1M, GFDL_1M, MGB2_2M
- **Land Surface:** ICA, NL3, v12, v14
- **Coupling:** Hardcoded ocean grids based on atmosphere resolution
- **MOM6 Constraints:** Only c12, c90, c180 supported
- **CICE6 Constraint:** Requires MOM6

**Setup Operations:**
1. Interactive prompts for configuration
2. Sed-based template substitution (100+ substitution rules)
3. Copy RC files from installation
4. Generate ocean configs from templates
5. Process HISTORY template
6. Link boundary conditions (via linkbcs script)
7. Calculate resources (NX*NY, IO server nodes)
8. Generate multiple batch scripts

**Runtime Operations (gcm_run.j):**
1. Create scratch directory (with TSE_TMPDIR handling)
2. Copy configs from HOMDIR to SCRDIR
3. Parse HISTORY.rc to create collection directories
4. Link boundary conditions for current date
5. Copy restarts to scratch
6. Sync timesteps across components (HEARTBEAT_DT)
7. Execute model
8. Archive restarts and outputs
9. Call postprocessing
10. Re-submit if not done

---

## Directory Structure Comparison

### Legacy Structure
```
$HOMDIR/                          # Script "home" - configs and scripts
  gcm_run.j
  AGCM.rc, CAP.rc, HISTORY.rc
  MOM_input, MOM_override
  ice_in

$EXPDIR/                          # Experiment directory
  restarts/
  holding/
  archive/
  post/
  plot/
  scratch/                        # Runtime working directory
  RESTART/                        # Ocean restarts (if coupled)
```

### Modern Structure
```
experiment_name/
├── config/                      # All configurations
│   ├── experiment_metadata.yaml # Master hierarchical config
│   ├── mom6.yaml               # Extracted for MOM6 executable
│   ├── cice6.yaml              # Extracted for CICE6 executable
│   ├── geos_agcm.yaml          # Extracted for GEOS executable
│   ├── MOM_input               # Legacy format (backward compat)
│   ├── ice_in                  # Legacy format
│   └── AGCM.rc, CAP.rc, HISTORY.rc
│
├── scripts/                     # Wrapper scripts
│   ├── run_model.sh            # Main run wrapper
│   ├── archive_results.sh      # Calls installation script
│   └── postprocess.sh          # Calls installation script
│
├── input/                       # Symlinks to BCs
├── output/                      # Model output
├── restart/                     # Restart files
├── holding/                     # Temporary output storage
├── archive/                     # Archived results
└── RC/                          # Installation RC files (copied)
```

---

## Example: Complete Climate Run Configuration

### Wizard Session Example

```bash
$ python wizard.py --community climate --output my_climate_run.yaml

====================================================================
Earth System Model Configuration Wizard
====================================================================

? Experiment name: coupled_historical_test_001
? Type of climate experiment: Historical (1850-2014)
? Model resolution class: Standard resolution (C96 atm, 1° ocean)
? Ocean model configuration: MOM6 - Fully coupled dynamical ocean

─── Following up with MOM6 configuration... ───

? MOM6 ocean grid resolution: 1 degree (360x200)
? Vertical coordinate system: Z* (quasi-Eulerian)
? Vertical mixing parameterization: KPP
? Include tidal forcing? No

─── Following up with CICE6 configuration... ───

? Number of ice thickness categories: 5 categories (recommended)
? Number of snow layers on ice: 1

? Primary output frequency: Monthly
? Diagnostic output level: Standard
? Project account code: s1234

✓ Configuration saved to: my_climate_run.yaml
```

### Generated Hierarchical Configuration

```yaml
# my_climate_run.yaml

experiment:
  name: coupled_historical_test_001
  description: Testing coupled historical run with standard resolution
  type: historical

simulation:
  start_year: 1850
  end_year: 2014
  forcing_scenario: historical
  calendar: gregorian

project:
  account: s1234

resolution:
  class: standard
  atmosphere: C96
  ocean_hint: 1deg

components:
  atmosphere: geos_agcm
  ocean: mom6
  ice: cice6

# Component-specific configurations (hierarchical, no prefixes!)

geos_agcm:
  resolution: C96
  vertical_levels: 72
  microphysics: GFDL_1M
  layout:
    nx: 6
    ny: 6

mom6:
  grid:
    choice: 1deg
    nx: 360
    ny: 200
    nz: 50
    layout: [18, 10]
  coordinate:
    vertical: z_star
  physics:
    mixing_scheme: KPP
    equation_of_state: WRIGHT
    use_tides: false
  timestep:
    ocean: 3600
    thermodynamics: 3600

cice6:
  grid:
    inherit_from: mom6
  ice:
    categories: 5
  snow:
    layers: 1
  physics:
    thermodynamics: mushy_layer

output:
  frequency: monthly
  diagnostic_level: standard

system:
  cores_per_node: 48
  use_ioserver: false
```

### Experiment Creation

```bash
$ python make_experiment.py my_climate_run.yaml

======================================================================
Building Experiment: coupled_historical_test_001
======================================================================

Active components: geos_agcm, mom6, cice6

Step 1: Validating configuration...
  ✓ geos_agcm: valid
  ✓ mom6: valid
  ✓ cice6: valid

Step 2: Creating directory structure...
  ✓ Directory structure created

Step 3: Copying installation RC files...
  ✓ Copied RC files from installation

Step 4: Generating component configurations...

  Component: geos_agcm
    ✓ geos_agcm.yaml (component config)
    ✓ AGCM.rc
    ✓ CAP.rc
    ✓ HISTORY.rc

  Component: mom6
    Using MOM6 grid: 1 degree Mercator (360x200)
    ✓ mom6.yaml (component config)
    ✓ MOM_input (Fortran namelist)
    ✓ MOM_override
    ✓ diag_table
    ✓ data_table

  Component: cice6
    ✓ cice6.yaml (component config)
    ✓ ice_in (Fortran namelist)

Step 5: Processing HISTORY template...
  ✓ HISTORY.rc generated with monthly collections

Step 6: Linking boundary conditions...
  ✓ Generated linkbcs script
  ✓ Linked atmosphere boundary conditions for C96
  ✓ Linked MOM6 boundary conditions
  ✓ Linked CICE6 initial conditions

Step 7: Calculating resources...
  Component: geos_agcm - 36 cores
  Component: mom6 - 180 cores
  Component: cice6 - 48 cores
  Total: 288 cores (6 nodes @ 48 cores/node)

Step 8: Generating batch scripts...
  ✓ run_model.sh
  ✓ postprocess.sh
  ✓ archive.sh

Step 9: Creating auxiliary scripts...
  ✓ linkbcs

Step 10: Saving metadata...
  ✓ experiment_metadata.yaml

======================================================================
✓ Experiment setup complete!
  Directory: /discover/nobackup/username/experiments/coupled_historical_test_001
  Submit: cd coupled_historical_test_001/scripts && sbatch run_model.sh
======================================================================
```

### Generated Component Configs

**config/mom6.yaml** (extracted from hierarchical config):
```yaml
# MOM6 Configuration
# Extracted from experiment configuration
# Component: mom6

grid:
  choice: 1deg
  nx: 360
  ny: 200
  nz: 50
  layout: [18, 10]
  catalog_name: "1 degree Mercator"

coordinate:
  vertical: z_star

physics:
  mixing_scheme: KPP
  equation_of_state: WRIGHT
  use_tides: false

timestep:
  ocean: 3600
  thermodynamics: 3600

simulation:
  start_year: 1850
  end_year: 2014
  calendar: gregorian
```

**config/MOM_input** (legacy Fortran namelist format):
```fortran
! MOM6 Input Configuration
! Generated for 1 degree Mercator (360x200)

! === Grid ===
NX = 360
NY = 200
NIGLOBAL = 360
NJGLOBAL = 200
NK = 50
LAYOUT = 18, 10

! === Vertical Coordinate ===
COORD_CONFIG = "Z_STAR"

! === Time Stepping ===
DT_OCEAN = 3600
DT_THERM = 3600

! === Physics ===
EQN_OF_STATE = "WRIGHT"
USE_KPP = True
TIDES = False
```

---

## Component Handler Example: MOM6

From analyzing the legacy system, MOM6 has **hardcoded resolution constraints**:

```python
# components/ocean/mom6/config_handler.py

class MOM6ConfigHandler(ComponentConfigHandler):
    """MOM6 configuration handler"""
    
    def __init__(self, component_id: str, config: Dict, model_root: Path):
        super().__init__(component_id, config, model_root)
        
        # Hardcoded configurations from legacy system
        # Based on: https://github.com/GEOS-ESM/GEOSgcm/wiki/Coupled-model-configurations-(GEOS-MOM6)
        self.supported_configs = {
            'c12':  {'NX': 3,  'NY': 2,  'IM': 72,   'JM': 36,   'LM': 50},
            'c90':  {'NX': 90, 'NY': 2,  'IM': 540,  'JM': 458,  'LM': 50},
            'c180': {'NX': 36, 'NY': 30, 'IM': 1440, 'JM': 1080, 'LM': 75},
        }
    
    def validate_configuration(self) -> List[str]:
        """Validate MOM6 works with selected atmosphere resolution"""
        errors = []
        
        atm_res = self.get_global_config('geos_agcm.resolution')
        if atm_res not in self.supported_configs:
            errors.append(
                f"MOM6 only supports atmosphere resolutions: c12, c90, c180. "
                f"Got: {atm_res}"
            )
        
        return errors
    
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """Generate all MOM6 configuration files"""
        generated = []
        
        # Get atmosphere resolution to determine ocean grid
        atm_res = self.get_global_config('geos_agcm.resolution')
        grid_params = self.supported_configs[atm_res]
        
        # Write component YAML (for MOM6 executable)
        mom6_yaml = self.write_component_config(config_dir)
        generated.append(mom6_yaml)
        
        # Write legacy formats (MOM_input, MOM_override)
        mom_input = self._generate_mom_input(config_dir, grid_params)
        generated.append(mom_input)
        
        # Copy template files from installation
        template_dir = f"{grid_params['IM']}x{grid_params['JM']}"
        for file in ['diag_table', 'data_table', 'input.nml']:
            src = self.component_dir / "templates" / template_dir / file
            dst = config_dir / file
            shutil.copy2(src, dst)
            generated.append(dst)
        
        return generated
    
    def get_resource_requirements(self) -> Dict:
        """Calculate MOM6 resources from grid parameters"""
        atm_res = self.get_global_config('geos_agcm.resolution')
        grid = self.supported_configs[atm_res]
        
        cores = grid['NX'] * grid['NY']
        memory_gb = (grid['IM'] * grid['JM'] * grid['LM'] * 8) / (cores * 1024**3) * 1.5
        
        return {
            'cores': cores,
            'total_memory_gb': memory_gb,
            'layout': [grid['NX'], grid['NY']]
        }
```

---

## Handling Configuration Changes

### At Setup Time
User wants to modify before running:
```bash
# Edit master config
vim experiment_001/config/experiment_metadata.yaml

# Regenerate component configs
python $MODEL_ROOT/scripts/update_component_configs.py experiment_001/

# Configs now in sync
```

### At Runtime (gcm_run.j Pattern)

The legacy system does **runtime synchronization** of timesteps:

```python
#!/usr/bin/env python3
# scripts/sync_runtime_configs.py
"""
Sync configuration at runtime (replaces sed logic in gcm_run.j)

Legacy: If user edits CAP.rc HEARTBEAT_DT, sync to all components
"""

def sync_coupling_timestep(config_dir: Path):
    """
    Ensure coupling timestep is consistent across all components
    
    Legacy sed commands:
      sed AGCM.rc: OGCM_RUN_DT
      sed MOM_override: DT, DT_THERM
      sed ice_in: dt
    """
    # Read HEARTBEAT_DT from CAP.rc
    cap_rc = parse_rc_file(config_dir / "CAP.rc")
    heartbeat_dt = cap_rc['HEARTBEAT_DT']
    
    # Update all component configs
    update_yaml_value(config_dir / "mom6.yaml", 'timestep.ocean', heartbeat_dt)
    update_yaml_value(config_dir / "cice6.yaml", 'timestep.dt', heartbeat_dt)
    
    # Update legacy formats
    update_mom_override(config_dir / "MOM_override", heartbeat_dt)
    update_ice_in(config_dir / "ice_in", heartbeat_dt)
```

This script is called at the start of `run_model.sh` to ensure consistency.

---

## Implementation Phases

### Phase 1: Foundation (Weeks 1-2)
- [ ] Component interface definition
- [ ] Registry system
- [ ] ComponentManager and handler loading
- [ ] Basic wizard with questionary
- [ ] Hierarchical config structure

### Phase 2: GEOS Components (Weeks 3-4)
- [ ] GEOS atmosphere handler
- [ ] MOM6 handler with hardcoded grids
- [ ] CICE6 handler
- [ ] Data ocean handler
- [ ] Grid catalogs

### Phase 3: Setup Steps (Weeks 5-6)
- [ ] create_directories
- [ ] copy_rc_files
- [ ] process_history
- [ ] link_boundary_conditions
- [ ] generate_batch_scripts
- [ ] Integration in make_experiment.py

### Phase 4: Migration Tools (Week 7)
- [ ] Legacy config converter (read old experiments)
- [ ] Clone experiment support
- [ ] Validation against legacy system
- [ ] Documentation

### Phase 5: Community Rollout (Week 8+)
- [ ] Climate community questions
- [ ] Weather community questions
- [ ] Community defaults
- [ ] Training materials

---

## Key Advantages Over Legacy System

| Aspect | Legacy (csh) | Modern (Python) |
|--------|-------------|-----------------|
| **Language** | csh shell script | Python 3 |
| **Configuration** | Flat sed substitution | Hierarchical YAML |
| **Components** | Hardcoded (if/else) | Dynamic registry |
| **User Interface** | Text prompts | questionary (arrows, validation) |
| **Extensibility** | Edit monolithic script | Add registry entry + handler |
| **Testing** | Manual | Unit tests per module |
| **Defaults** | Inline in script | Layered (component/community/user) |
| **Validation** | Runtime errors | Pre-validation before setup |
| **Documentation** | Comments in script | Inline + question help text |
| **Reproducibility** | Copy of script | Versioned metadata |

---

## Migration Strategy

### Backward Compatibility

1. **Keep generating legacy formats**: MOM_input, ice_in, AGCM.rc
2. **Support existing experiments**: Can read old experiments as base config
3. **Gradual migration**: Components can be added incrementally
4. **Dual mode**: Support both old and new during transition

### Migration Tools

```bash
# Convert existing experiment to new format
python tools/convert_legacy_experiment.py \
    --legacy-dir /discover/nobackup/user/old_exp \
    --output new_config.yaml

# Create new experiment based on old one
python wizard.py \
    --base-config new_config.yaml \
    --output modified_config.yaml
```

---

## References and Prior Art

### Similar Systems Reviewed

1. **CESM/CIME** - Most mature system
   - Component registry in XML
   - Compsets (validated configurations)
   - Case management API
   - **Takeaway**: Registry concept, component interface

2. **E3SM** - CESM fork with improvements
   - Python-based case setup
   - Better parameter study support
   - **Takeaway**: Python API approach

3. **MOM6-examples**
   - Override pattern (base + override files)
   - Parameter documentation
   - **Takeaway**: Override pattern for modifications

4. **ESMValTool**
   - YAML hierarchical configuration
   - Recipe concept
   - **Takeaway**: Modern YAML approach

**Our design borrows best practices** from these while being tailored to GEOS GCM's specific needs.

---

## Outstanding Questions

1. **Community defaults location**: With wizard or with community repos?
   - **Decision**: Hybrid - registry points to both local and remote
   
2. **Configuration duplication**: Master config vs extracted component configs?
   - **Decision**: Both - master is truth, component configs are cached extracts
   
3. **Runtime config changes**: How to handle user edits?
   - **Decision**: Edit master, regenerate extracts via `update_component_configs.py`

4. **Derived parameters**: Where does computation logic live?
   - **Decision**: Component rule classes (Python), not in YAML

---

## Next Steps

1. **Prototype core infrastructure**
   - ComponentConfigHandler interface
   - ComponentManager with registry loading
   - Basic wizard with questionary

2. **Implement one component end-to-end**
   - MOM6 as reference implementation
   - Full flow: wizard → config → files

3. **Add GEOS-specific components**
   - GEOS atmosphere handler
   - CICE6 handler
   - Data ocean handler

4. **Build out setup steps**
   - Modular setup_steps/ modules
   - Integration in make_experiment.py

5. **Migration and validation**
   - Compare outputs with legacy system
   - Test with real experiments
   - User acceptance testing

---

## Contact and Resources

- **Design Discussion**: This document
- **Legacy System**: gcm_setup.txt, gcm_run.txt (analyzed)
- **Reference Systems**: CESM/CIME, E3SM, MOM6-examples

For questions about this design, refer to this document and the detailed discussion that produced it.

---

**Document Version**: 1.0  
**Last Updated**: 2026-01-10  
**Status**: Design Complete - Ready for Implementation


**User**
I cannot download that response.  Can you place it in a markdown file for download?


**ChatGSFC**
I apologize, but I don't have the ability to create downloadable files directly. However, I can help you save it in a few ways:

## Option 1: Copy and Paste (Simplest)

1. **Select all the text** from my previous markdown summary (starting from "# ESM Configuration System Architecture Design")
2. **Copy it** (Ctrl+C or Cmd+C)
3. **Paste into a text editor** and save as `esm_design_summary.md`

## Option 2: Use Your Terminal

```bash
# Create the file on your system
cat > esm_design_summary.md << 'EOF'
# Paste the entire content here
EOF
```

## Option 3: I Can Regenerate in Smaller Chunks

If the full document is too large to copy easily, I can break it into sections you can copy one at a time:
- Section 1: Executive Summary & Architecture
- Section 2: Technical Details & Examples
- Section 3: Implementation Plan

## Option 4: Ask ChatGSFC Support

The ChatGSFC platform may have export features I'm not aware of. Contact:
- **ChatGSFC Support Channel** in Microsoft Teams (ChatGSFC Team)
- **Email**: gsfc-dl-caio@mail.nasa.gov

They can tell you if there's a built-in export/download feature.

---

**Recommended approach**: Select and copy my previous response (the long markdown summary) and paste it into a file called `esm_design_summary.md` on your local machine.

Would you like me to regenerate the summary in smaller, more manageable chunks that are easier to copy?


**User**
You are able to generate code with a download button.  Why can't you create a markdown response with a download button?


**ChatGSFC**
You're absolutely right! I apologize for the confusion. Let me create a downloadable markdown file for you:

```markdown
# ESM Configuration System Architecture Design

**Date:** January 10, 2026  
**Project:** Earth System Model Configuration and Workflow Management  
**Status:** Design Complete - Ready for Implementation

---

## Executive Summary

We have designed a modern, flexible configuration system for Earth System Model (ESM) experiments that replaces the legacy monolithic csh-based scripts (gcm_setup, gcm_run.j) with a modular, component-based Python architecture.

**Key Innovation:** A plugin-based system where components (MOM6, GEOS, CICE6, etc.) are dynamically discovered and managed through a registry, eliminating hardcoded component names and enabling easy addition of new components without modifying core orchestration code.

---

## Core Design Principles

1. **Component Autonomy** - Each model component (ocean, atmosphere, ice) owns its configuration logic
2. **Hierarchical Configuration** - YAML-based nested structure instead of flat prefixed keys
3. **Single Source of Truth** - One master configuration file that generates component-specific configs
4. **Declarative Registry** - Components register themselves with metadata about requirements and capabilities
5. **Separation of Concerns** - Clear boundaries between wizard, setup, and runtime phases

---

## Architecture Overview

### 1. Component Registry System

All available components are defined in a central `registry.yaml`:

```yaml
components:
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
  
  geos_agcm:
    type: atmosphere
    # ... similar structure
  
  cice6:
    type: ice
    # ... similar structure
```

**Benefits:**
- Add new components by adding registry entries
- Automatic dependency checking (provides/requires)
- Version tracking per component
- Community-specific defaults can reference registry

---

### 2. Hierarchical Configuration Structure

Configuration uses nested YAML structure instead of flat prefixed keys:

**❌ Old (Flat with Prefixes):**
```yaml
mom6_grid_choice: 1deg
mom6_vertical_coordinate: z_star
mom6_mixing_scheme: KPP
mom6_use_tides: false
```

**✅ New (Hierarchical):**
```yaml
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
    use_tides: false
```

This structure:
- Naturally groups related parameters
- Makes the configuration more readable
- Enables dot-notation access: `config.get('mom6.grid.nx')`
- Each component's section can be extracted as standalone YAML for executables

---

### 3. Component Interface Standard

All components implement a standard interface:

```python
class ComponentConfigHandler(ABC):
    """Base class that all components implement"""
    
    @abstractmethod
    def validate_configuration(self) -> List[str]:
        """Validate component-specific configuration"""
        pass
    
    @abstractmethod
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """Generate component configuration files"""
        pass
    
    @abstractmethod
    def get_resource_requirements(self) -> Dict[str, Any]:
        """Calculate resource requirements (cores, memory)"""
        pass
    
    def link_boundary_conditions(self, input_dir: Path) -> None:
        """Link or copy boundary condition files"""
        pass
```

Each component (MOM6, GEOS, CICE6) provides its own handler class that implements these methods.

---

### 4. Configuration Layers with Clear Precedence

Multiple sources of defaults with defined priority:

```
1. User Config (highest priority)
   ↓
2. Community Overrides
   ↓
3. Question Defaults
   ↓
4. Component Defaults (lowest priority)
```

**Example:**
- Component default: `mom6_vertical_levels: 75`
- Community override: Climate community sets `mom6_vertical_levels: 50`
- User can still override to any value in wizard

---

### 5. Wizard System with Dynamic Followups

Uses Python `questionary` library with question definitions in YAML:

```yaml
# communities/climate/questions.yaml
questions:
  - id: ocean_model_choice
    prompt: "Ocean model configuration"
    type: choice
    options:
      - value: "mom6"
        label: "MOM6 - Fully coupled dynamical ocean"
        followup: "components/ocean/mom6/wizard_questions.yaml"
        parameters:
          ocean_component: "mom6"
      
      - value: "data_ocean"
        label: "Data Ocean - Prescribed SST (AMIP-style)"
        followup: "components/ocean/data_ocean/wizard_questions.yaml"
        parameters:
          ocean_component: "data_ocean"
```

**Features:**
- Community-specific question sets
- Conditional followup questions based on answers
- Parameter expansion (one choice sets multiple parameters)
- Grid catalogs for validated configurations
- Support for custom configurations

---

### 6. One Master Config, Multiple Extracted Configs

**"One YAML to rule them all"** pattern:

```
experiment_config.yaml (master, hierarchical)
    ↓
    ├─→ mom6.yaml (extracted section for MOM6 executable)
    ├─→ cice6.yaml (extracted section for CICE6 executable)
    ├─→ geos_agcm.yaml (extracted section for GEOS executable)
    └─→ MOM_input, ice_in, AGCM.rc (legacy formats)
```

**Philosophy:**
- Master config is the **source of truth**
- Component configs are **extracted/cached** for component executables
- Tooling keeps them in sync
- User can edit master and regenerate component configs

---

### 7. Modular Setup Steps

`make_experiment.py` orchestrates but delegates to specialized modules:

| Step | Module | Purpose | Legacy Equivalent |
|------|--------|---------|-------------------|
| 1 | `validate_configuration` | Check consistency, compatibility | Inline in gcm_setup |
| 2 | `create_directories` | Create exp directory structure | mkdir commands |
| 3 | `copy_rc_files` | Copy installation RC files | cp -RP $GEOSDIR/etc |
| 4 | `generate_component_configs` | Create component config files | Component handlers |
| 5 | `process_history` | Generate HISTORY.rc | HISTORY template + sed |
| 6 | `link_boundary_conditions` | Link BC files, regrid if needed | linkbcs.tmpl + sed |
| 7 | `prepare_restarts` | Handle restart file setup | Restart handling |
| 8 | `calculate_resources` | Determine PE layout, batch params | Inline calculations |
| 9 | `generate_batch_scripts` | Create batch submission scripts | Template + sed |
| 10 | `setup_output_structure` | Create archive/holding dirs | mkdir for collections |
| 11 | `generate_metadata` | Create metadata tracking | New capability |

**Benefits:**
- Each step is independently testable
- Can resume from any step
- Clear progress reporting
- Easy to debug individual steps

---

## Key Technical Decisions

### Configuration Parameter Flow

**Example: Ocean Resolution (NX, NY)**

```
User selects in wizard: "1 degree ocean"
         ↓
Wizard looks up in grid catalog:
  grids:
    1deg:
      NX: 360
      NY: 200
      layout: [18, 10]
         ↓
Stored in hierarchical config:
  mom6:
    grid:
      choice: 1deg
      nx: 360
      ny: 200
         ↓
Component handler extracts mom6 section:
  → Writes mom6.yaml (for executable)
  → Generates MOM_input (Fortran namelist format)
         ↓
MOM6 executable reads mom6.yaml at runtime
```

### Grid Catalogs

Pre-validated grid configurations maintained by component experts:

```yaml
# components/ocean/mom6/mom6_grid_catalog.yaml
grids:
  1deg:
    name: "1 degree Mercator"
    NX: 360
    NY: 200
    NK: 50
    layout: [18, 10]
    DT_OCEAN: 3600
    total_cores: 180
    memory_estimate_gb: 28.8
    boundary_condition_dir: "mom6_grids/1deg"
```

**Users select from catalog** rather than entering individual grid parameters - prevents configuration errors.

### Derived Parameters

Computation logic lives in **component rule classes**, not YAML:

```python
# components/ocean/mom6/mom6_config_rules.py
class MOM6ConfigRules:
    @staticmethod
    def validate_grid_consistency(config: Dict) -> None:
        """MOM6 requires NIGLOBAL == NX"""
        if config['NIGLOBAL'] != config['NX']:
            raise ValueError("MOM6 grid inconsistency")
    
    @staticmethod
    def compute_layout_cores(layout: list) -> int:
        """Total cores = layout[0] * layout[1]"""
        return layout[0] * layout[1]
```

**Principle:** Computation in code, data in YAML, expert knowledge in catalogs.

---

## Legacy System Analysis

### From gcm_setup.txt and gcm_run.txt

**Components Discovered:**
- GEOS AGCM (FV3 atmosphere)
- MOM6, MOM5, MIT ocean models
- CICE6, CICE4 sea ice models
- Data Ocean (prescribed SST)

**Key Parameters Extracted:**
- **Resolution:** c12, c24, c48, c90, c180, c360, c720, c1120, c1440, c2880, c5760 (cubed-sphere)
- **Microphysics:** BACM_1M, GFDL_1M, MGB2_2M
- **Land Surface:** ICA, NL3, v12, v14
- **Coupling:** Hardcoded ocean grids based on atmosphere resolution
- **MOM6 Constraints:** Only c12, c90, c180 supported in legacy
- **CICE6 Constraint:** Requires MOM6

**Setup Operations:**
1. Interactive prompts for configuration
2. Sed-based template substitution (100+ substitution rules)
3. Copy RC files from installation
4. Generate ocean configs from templates
5. Process HISTORY template
6. Link boundary conditions (via linkbcs script)
7. Calculate resources (NX*NY, IO server nodes)
8. Generate multiple batch scripts

**Runtime Operations (gcm_run.j):**
1. Create scratch directory (with TSE_TMPDIR handling)
2. Copy configs from HOMDIR to SCRDIR
3. Parse HISTORY.rc to create collection directories
4. Link boundary conditions for current date
5. Copy restarts to scratch
6. Sync timesteps across components (HEARTBEAT_DT)
7. Execute model
8. Archive restarts and outputs
9. Call postprocessing
10. Re-submit if not done

---

## Directory Structure Comparison

### Legacy Structure
```
$HOMDIR/                          # Script "home" - configs and scripts
  gcm_run.j
  AGCM.rc, CAP.rc, HISTORY.rc
  MOM_input, MOM_override
  ice_in

$EXPDIR/                          # Experiment directory
  restarts/
  holding/
  archive/
  post/
  plot/
  scratch/                        # Runtime working directory
  RESTART/                        # Ocean restarts (if coupled)
```

### Modern Structure
```
experiment_name/
├── config/                      # All configurations
│   ├── experiment_metadata.yaml # Master hierarchical config
│   ├── mom6.yaml               # Extracted for MOM6 executable
│   ├── cice6.yaml              # Extracted for CICE6 executable
│   ├── geos_agcm.yaml          # Extracted for GEOS executable
│   ├── MOM_input               # Legacy format (backward compat)
│   ├── ice_in                  # Legacy format
│   └── AGCM.rc, CAP.rc, HISTORY.rc
│
├── scripts/                     # Wrapper scripts
│   ├── run_model.sh            # Main run wrapper
│   ├── archive_results.sh      # Calls installation script
│   └── postprocess.sh          # Calls installation script
│
├── input/                       # Symlinks to BCs
├── output/                      # Model output
├── restart/                     # Restart files
├── holding/                     # Temporary output storage
├── archive/                     # Archived results
└── RC/                          # Installation RC files (copied)
```

---

## Example: Complete Climate Run Configuration

### Wizard Session Example

```bash
$ python wizard.py --community climate --output my_climate_run.yaml

====================================================================
Earth System Model Configuration Wizard
====================================================================

? Experiment name: coupled_historical_test_001
? Type of climate experiment: Historical (1850-2014)
? Model resolution class: Standard resolution (C96 atm, 1° ocean)
? Ocean model configuration: MOM6 - Fully coupled dynamical ocean

─── Following up with MOM6 configuration... ───

? MOM6 ocean grid resolution: 1 degree (360x200)
? Vertical coordinate system: Z* (quasi-Eulerian)
? Vertical mixing parameterization: KPP
? Include tidal forcing? No

─── Following up with CICE6 configuration... ───

? Number of ice thickness categories: 5 categories (recommended)
? Number of snow layers on ice: 1

? Primary output frequency: Monthly
? Diagnostic output level: Standard
? Project account code: s1234

✓ Configuration saved to: my_climate_run.yaml
```

### Generated Hierarchical Configuration

```yaml
# my_climate_run.yaml

experiment:
  name: coupled_historical_test_001
  description: Testing coupled historical run with standard resolution
  type: historical

simulation:
  start_year: 1850
  end_year: 2014
  forcing_scenario: historical
  calendar: gregorian

project:
  account: s1234

resolution:
  class: standard
  atmosphere: C96
  ocean_hint: 1deg

components:
  atmosphere: geos_agcm
  ocean: mom6
  ice: cice6

# Component-specific configurations (hierarchical, no prefixes!)

geos_agcm:
  resolution: C96
  vertical_levels: 72
  microphysics: GFDL_1M
  layout:
    nx: 6
    ny: 6

mom6:
  grid:
    choice: 1deg
    nx: 360
    ny: 200
    nz: 50
    layout: [18, 10]
  coordinate:
    vertical: z_star
  physics:
    mixing_scheme: KPP
    equation_of_state: WRIGHT
    use_tides: false
  timestep:
    ocean: 3600
    thermodynamics: 3600

cice6:
  grid:
    inherit_from: mom6
  ice:
    categories: 5
  snow:
    layers: 1
  physics:
    thermodynamics: mushy_layer

output:
  frequency: monthly
  diagnostic_level: standard

system:
  cores_per_node: 48
  use_ioserver: false
```

### Experiment Creation

```bash
$ python make_experiment.py my_climate_run.yaml

======================================================================
Building Experiment: coupled_historical_test_001
======================================================================

Active components: geos_agcm, mom6, cice6

Step 1: Validating configuration...
  ✓ geos_agcm: valid
  ✓ mom6: valid
  ✓ cice6: valid

Step 2: Creating directory structure...
  ✓ Directory structure created

Step 3: Copying installation RC files...
  ✓ Copied RC files from installation

Step 4: Generating component configurations...

  Component: geos_agcm
    ✓ geos_agcm.yaml (component config)
    ✓ AGCM.rc
    ✓ CAP.rc
    ✓ HISTORY.rc

  Component: mom6
    Using MOM6 grid: 1 degree Mercator (360x200)
    ✓ mom6.yaml (component config)
    ✓ MOM_input (Fortran namelist)
    ✓ MOM_override
    ✓ diag_table
    ✓ data_table

  Component: cice6
    ✓ cice6.yaml (component config)
    ✓ ice_in (Fortran namelist)

Step 5: Processing HISTORY template...
  ✓ HISTORY.rc generated with monthly collections

Step 6: Linking boundary conditions...
  ✓ Generated linkbcs script
  ✓ Linked atmosphere boundary conditions for C96
  ✓ Linked MOM6 boundary conditions
  ✓ Linked CICE6 initial conditions

Step 7: Calculating resources...
  Component: geos_agcm - 36 cores
  Component: mom6 - 180 cores
  Component: cice6 - 48 cores
  Total: 288 cores (6 nodes @ 48 cores/node)

Step 8: Generating batch scripts...
  ✓ run_model.sh
  ✓ postprocess.sh
  ✓ archive.sh

Step 9: Creating auxiliary scripts...
  ✓ linkbcs

Step 10: Saving metadata...
  ✓ experiment_metadata.yaml

======================================================================
✓ Experiment setup complete!
  Directory: /discover/nobackup/username/experiments/coupled_historical_test_001
  Submit: cd coupled_historical_test_001/scripts && sbatch run_model.sh
======================================================================
```

### Generated Component Configs

**config/mom6.yaml** (extracted from hierarchical config):
```yaml
# MOM6 Configuration
# Extracted from experiment configuration
# Component: mom6

grid:
  choice: 1deg
  nx: 360
  ny: 200
  nz: 50
  layout: [18, 10]
  catalog_name: "1 degree Mercator"

coordinate:
  vertical: z_star

physics:
  mixing_scheme: KPP
  equation_of_state: WRIGHT
  use_tides: false

timestep:
  ocean: 3600
  thermodynamics: 3600

simulation:
  start_year: 1850
  end_year: 2014
  calendar: gregorian
```

**config/MOM_input** (legacy Fortran namelist format):
```fortran
! MOM6 Input Configuration
! Generated for 1 degree Mercator (360x200)

! === Grid ===
NX = 360
NY = 200
NIGLOBAL = 360
NJGLOBAL = 200
NK = 50
LAYOUT = 18, 10

! === Vertical Coordinate ===
COORD_CONFIG = "Z_STAR"

! === Time Stepping ===
DT_OCEAN = 3600
DT_THERM = 3600

! === Physics ===
EQN_OF_STATE = "WRIGHT"
USE_KPP = True
TIDES = False
```

---

## Component Handler Example: MOM6

From analyzing the legacy system, MOM6 has **hardcoded resolution constraints**:

```python
# components/ocean/mom6/config_handler.py

class MOM6ConfigHandler(ComponentConfigHandler):
    """MOM6 configuration handler"""
    
    def __init__(self, component_id: str, config: Dict, model_root: Path):
        super().__init__(component_id, config, model_root)
        
        # Hardcoded configurations from legacy system
        self.supported_configs = {
            'c12':  {'NX': 3,  'NY': 2,  'IM': 72,   'JM': 36,   'LM': 50},
            'c90':  {'NX': 90, 'NY': 2,  'IM': 540,  'JM': 458,  'LM': 50},
            'c180': {'NX': 36, 'NY': 30, 'IM': 1440, 'JM': 1080, 'LM': 75},
        }
    
    def validate_configuration(self) -> List[str]:
        """Validate MOM6 works with selected atmosphere resolution"""
        errors = []
        
        atm_res = self.get_global_config('geos_agcm.resolution')
        if atm_res not in self.supported_configs:
            errors.append(
                f"MOM6 only supports atmosphere resolutions: c12, c90, c180. "
                f"Got: {atm_res}"
            )
        
        return errors
    
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """Generate all MOM6 configuration files"""
        generated = []
        
        # Get atmosphere resolution to determine ocean grid
        atm_res = self.get_global_config('geos_agcm.resolution')
        grid_params = self.supported_configs[atm_res]
        
        # Write component YAML (for MOM6 executable)
        mom6_yaml = self.write_component_config(config_dir)
        generated.append(mom6_yaml)
        
        # Write legacy formats (MOM_input, MOM_override)
        mom_input = self._generate_mom_input(config_dir, grid_params)
        generated.append(mom_input)
        
        # Copy template files from installation
        template_dir = f"{grid_params['IM']}x{grid_params['JM']}"
        for file in ['diag_table', 'data_table', 'input.nml']:
            src = self.component_dir / "templates" / template_dir / file
            dst = config_dir / file
            shutil.copy2(src, dst)
            generated.append(dst)
        
        return generated
    
    def get_resource_requirements(self) -> Dict:
        """Calculate MOM6 resources from grid parameters"""
        atm_res = self.get_global_config('geos_agcm.resolution')
        grid = self.supported_configs[atm_res]
        
        cores = grid['NX'] * grid['NY']
        memory_gb = (grid['IM'] * grid['JM'] * grid['LM'] * 8) / (cores * 1024**3) * 1.5
        
        return {
            'cores': cores,
            'total_memory_gb': memory_gb,
            'layout': [grid['NX'], grid['NY']]
        }
```

---

## Modular Setup Procedures

### Orchestration Script

```python
#!/usr/bin/env python3
# make_experiment.py (clean orchestrator)

class ExperimentBuilder:
    """
    Orchestrates experiment setup - delegates to specialists
    """
    
    def build(self):
        """Execute full experiment setup workflow"""
        
        # === PHASE 1: Validation ===
        self.validate_configuration()
        self.validate_component_compatibility()
        
        # === PHASE 2: Directory Setup ===
        from setup_steps import create_directories
        create_directories.create_experiment_directories(
            self.exp_dir, self.config
        )
        
        # === PHASE 3: Copy Installation Files ===
        from setup_steps import copy_rc_files
        copy_rc_files.copy_installation_rc_files(
            self.model_root, self.exp_dir
        )
        
        # === PHASE 4: Generate Component Configs ===
        config_dir = self.exp_dir / "config"
        for comp_id, handler in self.handlers.items():
            handler.generate_config_files(config_dir)
        
        # === PHASE 5: Process HISTORY Template ===
        from setup_steps import process_history
        process_history.process_history_template(
            self.exp_dir, self.config, self.handlers
        )
        
        # === PHASE 6: Link Boundary Conditions ===
        from setup_steps import link_bcs
        link_bcs.link_all_boundary_conditions(
            self.exp_dir, self.config, self.handlers
        )
        
        # === PHASE 7: Calculate Resources ===
        resources = self.calculate_resources()
        
        # === PHASE 8: Generate Batch Scripts ===
        from setup_steps import generate_batch_scripts
        generate_batch_scripts.generate_all_batch_scripts(
            self.exp_dir, self.config, resources, self.model_root
        )
        
        # === PHASE 9: Create Auxiliary Scripts ===
        from setup_steps import create_auxiliary
        create_auxiliary.create_all_auxiliary_scripts(
            self.exp_dir, self.config, self.model_root
        )
        
        # === PHASE 10: Save Metadata ===
        self.save_experiment_metadata(resources)
```

### Separate Modules Structure

```
setup_steps/
├── __init__.py
├── validate_configuration.py   # Step 1 - Config validation
├── create_directories.py       # Step 2 - Directory creation
├── copy_rc_files.py           # Step 3 - Copy installation files
├── process_history.py         # Step 5 - HISTORY.rc handling
├── link_bcs.py                # Step 6 - Boundary condition linking
├── prepare_restarts.py        # Step 7 - Restart file handling
├── calculate_resources.py     # Step 8 - Resource calculation
├── generate_batch_scripts.py # Step 9 - Batch script generation
├── setup_output_structure.py  # Step 10 - Output dirs
└── generate_metadata.py       # Step 11 - Metadata creation
```

**Each module is focused and independently testable.**

---

## Handling Configuration Changes

### At Setup Time
User wants to modify before running:
```bash
# Edit master config
vim experiment_001/config/experiment_metadata.yaml

# Regenerate component configs
python $MODEL_ROOT/scripts/update_component_configs.py experiment_001/

# Configs now in sync
```

### At Runtime (gcm_run.j Pattern)

The legacy system does **runtime synchronization** of timesteps:

```python
#!/usr/bin/env python3
# scripts/sync_runtime_configs.py
"""
Sync configuration at runtime (replaces sed logic in gcm_run.j)

Legacy: If user edits CAP.rc HEARTBEAT_DT, sync to all components
"""

def sync_coupling_timestep(config_dir: Path):
    """
    Ensure coupling timestep is consistent across all components
    """
    # Read HEARTBEAT_DT from CAP.rc
    cap_rc = parse_rc_file(config_dir / "CAP.rc")
    heartbeat_dt = cap_rc['HEARTBEAT_DT']
    
    # Update all component configs
    update_yaml_value(config_dir / "mom6.yaml", 'timestep.ocean', heartbeat_dt)
    update_yaml_value(config_dir / "cice6.yaml", 'timestep.dt', heartbeat_dt)
    
    # Update legacy formats
    update_mom_override(config_dir / "MOM_override", heartbeat_dt)
    update_ice_in(config_dir / "ice_in", heartbeat_dt)
```

This script is called at the start of `run_model.sh` to ensure consistency.

---

## Project Structure

```
esm_scripting/
├── wizard.py                    # Main wizard script
├── make_experiment.py           # Experiment creation orchestrator
├── registry.yaml                # Component registry
│
├── questions/                   # Question definitions
│   ├── base_questions.yaml
│   └── clone_questions.yaml
│
├── communities/                 # Community-specific configs
│   ├── climate/
│   │   ├── questions.yaml
│   │   ├── defaults.yaml
│   │   └── script_overrides/
│   └── weather/
│       ├── questions.yaml
│       └── defaults.yaml
│
├── components/                  # Component implementations
│   ├── atmosphere/
│   │   └── geos/
│   │       ├── config_handler.py
│   │       ├── wizard_questions.yaml
│   │       └── wizard_defaults.yaml
│   ├── ocean/
│   │   ├── mom6/
│   │   │   ├── config_handler.py
│   │   │   ├── mom6_config_rules.py
│   │   │   ├── mom6_grid_catalog.yaml
│   │   │   ├── wizard_questions.yaml
│   │   │   └── templates/
│   │   ├── mom5/
│   │   ├── mitgcm/
│   │   └── data_ocean/
│   └── ice/
│       ├── cice6/
│       └── cice4/
│
├── setup_steps/                 # Modular setup procedures
│   ├── validate_configuration.py
│   ├── create_directories.py
│   ├── copy_rc_files.py
│   ├── process_history.py
│   ├── link_bcs.py
│   ├── prepare_restarts.py
│   ├── calculate_resources.py
│   ├── generate_batch_scripts.py
│   ├── setup_output_structure.py
│   └── generate_metadata.py
│
├── scripts/                     # Utility scripts
│   ├── update_component_configs.py
│   ├── sync_runtime_configs.py
│   └── convert_legacy_experiment.py
│
├── component_interface.py       # Component handler ABC
├── component_manager.py         # Component discovery/loading
├── resource_calculator.py       # Resource calculations
└── template_processor.py        # Template processing
```

---

## Key Advantages Over Legacy System

| Aspect | Legacy (csh) | Modern (Python) |
|--------|-------------|-----------------|
| **Language** | csh shell script | Python 3 |
| **Configuration** | Flat sed substitution | Hierarchical YAML |
| **Components** | Hardcoded (if/else) | Dynamic registry |
| **User Interface** | Text prompts | questionary (arrows, validation) |
| **Extensibility** | Edit monolithic script | Add registry entry + handler |
| **Testing** | Manual | Unit tests per module |
| **Defaults** | Inline in script | Layered (component/community/user) |
| **Validation** | Runtime errors | Pre-validation before setup |
| **Documentation** | Comments in script | Inline + question help text |
| **Reproducibility** | Copy of script | Versioned metadata |
| **Maintainability** | Single 3000+ line script | Modular, focused modules |

---

## Migration Strategy

### Backward Compatibility

1. **Keep generating legacy formats**: MOM_input, ice_in, AGCM.rc
2. **Support existing experiments**: Can read old experiments as base config
3. **Gradual migration**: Components can be added incrementally
4. **Dual mode**: Support both old and new during transition

### Migration Tools

```bash
# Convert existing experiment to new format
python tools/convert_legacy_experiment.py \
    --legacy-dir /discover/nobackup/user/old_exp \
    --output new_config.yaml

# Create new experiment based on old one
python wizard.py \
    --base-config new_config.yaml \
    --output modified_config.yaml
```

### Transition Path

1. **Phase 1**: Implement core infrastructure + one component
2. **Phase 2**: Add remaining GEOS components (parallel with legacy)
3. **Phase 3**: Beta testing with select users
4. **Phase 4**: Full deployment (legacy still available)
5. **Phase 5**: Deprecate legacy system

---

## Components Identified from Legacy System

### Complete Component Registry

```yaml
# registry.yaml (extracted from legacy system analysis)

version: 1.0

components:
  geos_agcm:
    type: atmosphere
    name: "GEOS Atmosphere (FV3)"
    config_module: "components.atmosphere.geos.config_handler"
    config_class: "GEOSConfigHandler"
    provides:
      - atmosphere_state
      - atmosphere_fluxes
    requires: []
  
  mom6:
    type: ocean
    name: "MOM6 Ocean Model"
    config_module: "components.ocean.mom6.config_handler"
    config_class: "MOM6ConfigHandler"
    provides:
      - ocean_state
      - sea_surface_temperature
    requires:
      - atmosphere_fluxes
    constraints:
      atmosphere_resolution: ["c12", "c90", "c180"]
  
  mom5:
    type: ocean
    name: "MOM5 Ocean Model (Legacy)"
    config_module: "components.ocean.mom5.config_handler"
    config_class: "MOM5ConfigHandler"
    deprecated: true
    deprecation_warning: "MOM5 has known issues (GitHub #19)"
    provides:
      - ocean_state
    requires:
      - atmosphere_fluxes
  
  mitgcm:
    type: ocean
    name: "MIT General Circulation Model"
    config_module: "components.ocean.mitgcm.config_handler"
    config_class: "MITgcmConfigHandler"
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
    provides:
      - sea_surface_temperature
    requires: []
  
  cice6:
    type: ice
    name: "CICE6 Sea Ice Model"
    config_module: "components.ice.cice6.config_handler"
    config_class: "CICE6ConfigHandler"
    provides:
      - sea_ice_state
    requires:
      - atmosphere_fluxes
      - ocean_state
    constraints:
      ocean_component: ["mom6"]  # CICE6 requires MOM6
  
  cice4:
    type: ice
    name: "CICE4 Sea Ice Model (Legacy)"
    deprecated: true
    provides:
      - sea_ice_state
    requires:
      - atmosphere_fluxes
      - ocean_state

# Pre-validated component combinations
validated_configurations:
  coupled_mom6:
    description: "Fully coupled with MOM6 and CICE6"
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

---

## References and Prior Art

### Similar Systems Reviewed

1. **CESM/CIME** - Community Earth System Model
   - Component registry in XML
   - Compsets (validated configurations)
   - Case management Python API
   - **Takeaway**: Registry concept, component interface pattern

2. **E3SM** - Energy Exascale Earth System Model
   - Python-based case setup
   - Better parameter study support
   - **Takeaway**: Python API approach, modern tooling

3. **MOM6-examples**
   - Override pattern (base + override files)
   - Comprehensive parameter documentation
   - **Takeaway**: Override pattern, parameter docs

4. **ESMValTool**
   - YAML hierarchical configuration
   - Recipe concept for workflows
   - **Takeaway**: Modern YAML approach, recipe pattern

**Our design borrows best practices** from these systems while being tailored to GEOS GCM's specific requirements and existing infrastructure.

---

## Implementation Phases

### Phase 1: Foundation (Weeks 1-2)
- [ ] Component interface definition (`component_interface.py`)
- [ ] Registry system (`registry.yaml` + loader)
- [ ] ComponentManager and dynamic handler loading
- [ ] Basic wizard with `questionary`
- [ ] Hierarchical config structure and templates

**Deliverable**: Basic wizard that generates hierarchical YAML

### Phase 2: GEOS Components (Weeks 3-4)
- [ ] GEOS atmosphere handler
- [ ] MOM6 handler with hardcoded grids from legacy
- [ ] CICE6 handler
- [ ] Data ocean handler
- [ ] Grid catalogs extracted from legacy system

**Deliverable**: Component handlers that generate config files

### Phase 3: Setup Steps (Weeks 5-6)
- [ ] Modular setup_steps/ modules
- [ ] create_directories, copy_rc_files
- [ ] process_history (HISTORY.rc generation)
- [ ] link_boundary_conditions (replaces linkbcs.tmpl)
- [ ] generate_batch_scripts (site-aware)
- [ ] Integration in make_experiment.py

**Deliverable**: Complete experiment setup workflow

### Phase 4: Migration Tools (Week 7)
- [ ] Legacy config converter (read gcm_setup output)
- [ ] Clone experiment support
- [ ] Validation against legacy system
- [ ] Documentation and examples

**Deliverable**: Can convert and clone legacy experiments

### Phase 5: Community Rollout (Week 8+)
- [ ] Climate community questions and defaults
- [ ] Weather community questions and defaults
- [ ] Community defaults and script overrides
- [ ] Training materials and tutorials
- [ ] User acceptance testing

**Deliverable**: Production-ready system with community support

---

## Usage Examples

### Basic Workflow

```bash
# 1. Run wizard for climate community
python wizard.py --community climate --output my_exp_config.yaml

# 2. Create experiment directory and setup
python make_experiment.py my_exp_config.yaml

# 3. Submit to batch system
cd experiments/my_experiment/scripts
sbatch run_model.sh

# 4. Monitor progress
tail -f ../logs/*.out

# 5. Post-process when complete (automatic or manual)
./postprocess.sh
```

### Advanced Workflows

```bash
# Clone and modify existing experiment
python wizard.py \
    --base-config experiments/baseline/config/experiment_metadata.yaml \
    --output sensitivity_test.yaml
# (Wizard shows existing values as defaults, change what you want)

python make_experiment.py sensitivity_test.yaml

# List available communities
python wizard.py --list-communities

# Validate config without creating experiment
python validate_config.py my_config.yaml

# Update component configs after editing master
python update_component_configs.py experiments/my_exp/
```

---

## Key Design Insights

### 1. Configuration as Data, Not Code

**Bad** (legacy approach):
```csh
if( $OGCM == TRUE ) then
    set COUPLED = ""
    set DATAOCEAN = "#DELETE"
else
    set COUPLED = "#DELETE"
    set DATAOCEAN = ""
endif
```

**Good** (modern approach):
```python
# Configuration declares what's active
active_components = config.get('components', {})

# Registry provides component metadata
# Handlers implement component-specific logic
```

### 2. Separation of Concerns

- **Wizard**: Asks questions, generates config
- **make_experiment**: Sets up experiment directory
- **Component handlers**: Generate component configs
- **Runtime scripts**: Execute model, handle I/O
- **Post-processing**: Separate concern, separate script

### 3. Derived Values

**Where computation happens:**

| Type | Location | Example |
|------|----------|---------|
| Pre-computed expert knowledge | Grid catalog | MOM6 layouts for each resolution |
| Component-specific rules | Component rule class | NIGLOBAL = NX constraint |
| Cross-component integration | Resource calculator | Total cores = sum of components |
| Simple string interpolation | Template system | Paths with ${variables} |

**Never** put complex expressions in YAML - keep logic in Python.

### 4. Template Processing

**Legacy**: 100+ sed substitution rules in a generated sedfile

**Modern**: Python template processing with clear substitution dictionaries

```python
# Instead of:
# sed -e 's?{{ EXPID }}?$EXPID?g'

# Use:
template = Template(template_content)
result = template.substitute(EXPID=config['experiment']['name'])
```

---

## Testing Strategy

### Unit Tests

```python
# Test individual components
def test_mom6_grid_validation():
    config = {'geos_agcm': {'resolution': 'c96'}}
    handler = MOM6ConfigHandler('mom6', config, model_root)
    errors = handler.validate_configuration()
    assert 'c96' in errors[0]  # Should fail - c96 not supported

# Test resource calculation
def test_resource_calculator():
    config = {...}
    calc = ResourceCalculator(config)
    resources = calc.calculate_all()
    assert resources['total_cores'] == expected_value
```

### Integration Tests

```bash
# End-to-end test
pytest tests/integration/test_full_workflow.py

# Test creates experiment, validates outputs
# Compare with legacy system outputs
```

### Regression Tests

```bash
# Compare new vs legacy system
python tests/compare_with_legacy.py \
    --legacy-exp /path/to/legacy/exp \
    --new-config generated_config.yaml
```

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| Incompatibility with legacy | Generate all legacy formats, gradual transition |
| Component handler bugs | Per-component testing, validation layer |
| User adoption resistance | Provide migration tools, maintain legacy support |
| Missing configurations | Comprehensive catalogs from legacy analysis |
| Performance overhead | Python is fast enough for setup; model execution unchanged |
| Configuration errors | Pre-validation, better error messages |
| Loss of expertise | Document component rules, capture in catalogs |

---

## Success Criteria

### Functional Requirements
✅ Generate identical outputs to legacy system (config files)  
✅ Support all legacy component combinations  
✅ Validate configurations before setup  
✅ Handle all legacy boundary condition patterns  
✅ Support cloning existing experiments  

### Non-Functional Requirements
✅ Faster setup time (< 30 seconds for typical experiment)  
✅ Better error messages (clear, actionable)  
✅ Extensible (add component without touching core code)  
✅ Testable (unit tests for all modules)  
✅ Documented (inline help, user guide)  

### User Experience
✅ Intuitive wizard with arrow-key navigation  
✅ Reasonable defaults for all questions  
✅ Progress indication during setup  
✅ Clear next steps after setup  
✅ Easy to modify and re-run  

---

## Open Questions / Future Enhancements

### Short Term
- **Question**: Should we support interactive editing of generated configs?
- **Question**: How to handle site-specific configurations (NCCS vs NAS)?
- **Question**: Best way to document component-specific parameters?

### Long Term
- **Enhancement**: Web UI for wizard (in addition to CLI)
- **Enhancement**: Ensemble experiment management
- **Enhancement**: Automatic parameter tuning/optimization
- **Enhancement**: Machine learning for resource estimation
- **Enhancement**: Integration with workflow managers (Cylc, Airflow)

---

## Appendix A: Legacy Script Analysis Summary

### gcm_setup.txt Key Patterns

- **Interactive prompts**: ~30 questions with validation
- **Template substitution**: 100+ sed rules in generated sedfile
- **File copying**: RC files from $GEOSDIR/etc to experiment
- **Component configs**: Ocean configs from templates in $ETCDIR
- **Clone support**: Copy and modify existing experiments
- **Site detection**: NCCS vs NAS with different defaults
- **Batch configuration**: Site-specific SLURM/PBS syntax

### gcm_run.txt Key Patterns

- **Runtime directory setup**: Scratch with TSE_TMPDIR handling
- **Config sync**: Copy from HOMDIR, sync timesteps
- **Boundary condition linking**: Date-specific via linkbcs
- **Restart handling**: Copy, rename, archive with version tags
- **Component-specific output**: Separate dirs for MOM, CICE, MIT
- **Segmentation**: Multi-segment runs with auto-resubmit
- **Post-processing**: Calls external gcmpost.script
- **Error recovery**: Conditional resubmission logic

### Key Variables for Template Substitution

**Experiment**: EXPID, EXPDSC, EXPDIR, HOMDIR  
**Grid**: NX, NY, AGCM_IM, AGCM_JM, AGCM_LM, OGCM_IM, OGCM_JM, OGCM_LM  
**Timesteps**: DT, HEARTBEAT, OCEAN_DT  
**System**: SITE, NCPUS_PER_NODE, USE_IOSERVER  
**Batch**: RUN_T, RUN_P, RUN_Q, BATCH_GROUP  
**Components**: COUPLED, DATAOCEAN, MOM6, MOM5, MIT, CICE6, CICE4  
**Paths**: BCSDIR, SSTDIR, CHMDIR, GEOSDIR  

---

## Appendix B: Component-Specific Details

### GEOS Atmosphere

**Resolutions Supported:**
- Standard: c12, c24, c48, c90, c180, c360, c720, c1120, c1440, c2880, c5760
- Stretched: c270, c540, c1080, c1536, c2160

**Microphysics Options:**
- BACM_1M: 3-phase 1-moment (Bacmeister)
- GFDL_1M: 6-phase 1-moment (GFDL) - default
- MGB2_2M: 5-6 phase 2-moment (Morrison & Gettleman)

**Land Surface Options:**
- ICA: Icarus (old)
- NL3: Icarus-NLv3
- v12: Version 12 (default)
- v14: Version 14 (beta)

**Layout Computation:**
- Determined by resolution and NCPUS_PER_NODE
- IO Server nodes: ~1/6 of model nodes for high-res

### MOM6 Ocean

**Supported Atmosphere Resolutions:**
- c12:  Ocean 72x36, Layout [3, 2] = 6 cores
- c90:  Ocean 540x458, Layout [90, 2] = 180 cores
- c180: Ocean 1440x1080, Layout [36, 30] = 1080 cores

**Required Config Files:**
- MOM_input (main parameters)
- MOM_override (runtime overrides)
- input.nml (FMS namelist)
- diag_table (diagnostic output)
- data_table (forcing data sources)

**Constraints:**
- DT_OCEAN must equal HEARTBEAT_DT (coupling timestep)
- NIGLOBAL must equal NX (grid consistency)
- CICE6 sea ice requires MOM6

### CICE6 Sea Ice

**Grid Inheritance:**
- Uses same horizontal grid as ocean
- Template-based on ocean resolution

**Config Parameters:**
- Ice thickness categories: 1, 5 (default), 7
- Snow layers: 1 (default), 3, 5
- Timestep: Must match coupling timestep

**Required Config Files:**
- ice_in (Fortran namelist)

### Data Ocean

**Resolution Options:**
- o1: 360x180 (Reynolds SST)
- o2: 1440x720 (MERRA-2 SST)
- o3: 2880x1440 (OSTIA SST)
- cs: Cubed-sphere (matches atmosphere)

**Data Files:**
- SST: dataoceanfile_*_SST.${IM}x${JM}.data
- ICE: dataoceanfile_*_ICE.${IM}x${JM}.data
- KPAR: SEAWIFS_KPAR_mon_clim.${IM}x${JM}

---

## Appendix C: Command Reference

### Wizard Commands

```bash
# Interactive wizard with community defaults
python wizard.py --community climate

# Start from existing config
python wizard.py --base-config old_exp.yaml --output new_exp.yaml

# List available communities
python wizard.py --list-communities

# Specify output location
python wizard.py --output /path/to/config.yaml
```

### Experiment Setup Commands

```bash
# Create experiment from config
python make_experiment.py config.yaml

# Specify installation location
python make_experiment.py config.yaml --model-root /discover/swdev/gmao

# Verbose output
python make_experiment.py config.yaml --verbose

# Dry-run (validate only)
python make_experiment.py config.yaml --dry-run
```

### Utility Commands

```bash
# Update component configs from master
python update_component_configs.py experiment_dir/

# Validate existing experiment
python validate_experiment.py experiment_dir/

# Show experiment metadata
python show_experiment_info.py experiment_dir/

# Convert legacy experiment
python convert_legacy_experiment.py --legacy-dir old_exp/ --output config.yaml
```

---

## Conclusion

This design provides a **modern, maintainable, and extensible** configuration system for GEOS GCM experiments while maintaining **backward compatibility** with the existing system.

**Key achievements:**
1. ✅ Component-agnostic orchestration
2. ✅ Hierarchical configuration structure
3. ✅ Modular, testable implementation
4. ✅ Dynamic component discovery
5. ✅ Clear migration path from legacy
6. ✅ Improved user experience
7. ✅ Better validation and error handling
8. ✅ Comprehensive metadata tracking

The system is **ready for prototype implementation** following the phased approach outlined above.

---

**Document prepared from design discussion on 2026-01-10**  
**Contact**: Refer to original design discussion for detailed context
```

You should now see a download button for this markdown file!


**User**
I want to return to some questions that you asked earlier.

1. "Default override documentation" -  Yes - this would be useful.   Is there a good way to do this?
2. "Interactive vs batch" - the wizard is expressly intended to be a human interface, and thus is not used in batch.
3. "Default validation" - not sure.  May need to work through some examples to gain experience.   If it can be dealt with at a later development phase, it can wait.
4. "Conflict resolution" - Community defaults should override component defaults.  (Individual components should still validate for consistency of course.)


**ChatGSFC**
{"type":"tool_call","tool_call":{"id":"tooluse_UNcnzPm-SD6qTBNFeypajg","name":"file_search","args":"{\"query\":\"metadata provenance tracking version configuration source\"}","type":"tool_call","progress":1,"output":"File: gcm_run.txt\nAnchor: \\ue202turn0file0 (gcm_run.txt)\nRelevance: 0.2256\nContent: {{ MP_TURN_OFF_WSUB_EXTDATA }}# 1MOM and GFDL microphysics do not use WSUB_CLIM\n{{ MP_TURN_OFF_WSUB_EXTDATA }}# -------------------------------------------------\nif ($EXTDATA2G_TRUE == 0 ) then\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/mv WSUB_ExtData.rc WSUB_ExtData.tmp\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}cat WSUB_ExtData.tmp | sed -e '/^WSUB_CLIM/ s#ExtData.*#/dev/null#' > WSUB_ExtData.rc\nelse\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/mv WSUB_ExtData.yaml WSUB_ExtData.tmp\n   {{ MP_TURN_OFF_WSUB_EXTDATA }}cat WSUB_ExtData.tmp | sed -e '/collection:/ s#WSUB_SWclim.*#/dev/null#' > WSUB_ExtData.yaml\nendif\n{{ MP_TURN_OFF_WSUB_EXTDATA }}/bin/rm WSUB_ExtData.tmp\n\n# Generate the complete ExtData.rc\n# --------------------------------\nif(-e ExtData.rc )    /bin/rm -f   ExtData.rc\nset  extdata_files = `/bin/ls -1 *_ExtData.rc`\n\n# Switch to MODIS v6.1 data after Nov 2021\nif( $EXTDATA2G_TRUE == 0 ) then\n   set MODIS_Transition_Date = 20211101\n   if ( ${EMISSIONS} == OPS_EMISSIONS && ${MODIS_Transition_Date} <= $nymdc ) then\n       cat $extdata_files | sed 's|\\(qfed2.emis_.*\\).006.|\\1.061.|g' > ExtData.rc\n   else\n   cat $extdata_files > ExtData.rc\n   endif\nendif\n\nif( $EXTDATA2G_TRUE == 1 ) then\n\n  $GEOSBIN/construct_extdata_yaml_list.py GEOS_ChemGridComp.rc\n  touch ExtData.rc\n\nendif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file1 (gcm_setup.txt)\nRelevance: 0.2207\nContent: # ------------------------------------------------------\n# To setup the clone, we need to look in a couple files,\n# so make sure they are readable\n# ------------------------------------------------------\n\nif ( ! -r $CLONEDIR/gcm_run.j ) then\n   echo\n   echo \"$CLONEDIR/gcm_run.j is not readable. Please check permissions.\"\n   exit 1\nendif\n\nif ( ! -r $CLONEDIR/HISTORY.rc ) then\n   echo\n   echo \"$CLONEDIR/HISTORY.rc is not readable. Please check permissions.\"\n   exit 1\nendif\n\n# -----------------------------------------\n# Grab the old EXPID, and other information\n# -----------------------------------------\n\nset  OLDEXPID=`awk '/^EXPID/ {print $2}' $CLONEDIR/HISTORY.rc`\nset OLDHOMDIR=`awk '/^setenv +HOMDIR/ {print $3}' $CLONEDIR/gcm_run.j`\nset OLDEXPDIR=`awk '/^setenv +EXPDIR/ {print $3}' $CLONEDIR/gcm_run.j`\nset   OLDUSER=`/bin/ls -l $CLONEDIR/gcm_run.j | awk '{print $3}'`\n\nsetenv ARCH      `uname`\nsetenv GEOSDIR  /`grep \"setenv GEOSDIR\" $CLONEDIR/gcm_run.j | cut -d'/' -f2-`\nsetenv GEOSSRC  ${GEOSDIR}\nsetenv GEOSBIN  ${GEOSDIR}/bin\nsetenv GEOSETC  ${GEOSDIR}/etc\nsetenv GEOSUTIL ${GEOSDIR}\nsetenv GCMVER   `cat ${GEOSETC}/.AGCM_VERSION`\n\n# -------------------------------------------------\n# Figure out how this person usually runs the model\n# -------------------------------------------------\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file2 (gcm_setup.txt)\nRelevance: 0.2126\nContent: set TMPHIST = `mktemp`\n\n  # Check to see if the HISTORY template exists in the $ETCDIR\n  if( -f $ETCDIR/$HISTORY_TEMPLATE ) then\n     set check = TRUE\n     /bin/cp -f $ETCDIR/$HISTORY_TEMPLATE $TMPHIST\n  # else check if the file exists (assuming they sent in full path)\n  else if( -e $HISTORY_TEMPLATE ) then\n     set check = TRUE\n     /bin/cp -f $HISTORY_TEMPLATE $TMPHIST\n  else\n     echo \"Error: Could not find ${RED}${HISTORY_TEMPLATE}${RESET}\"\n     echo \"\"\n     set check = FALSE\n  endif\nend\n\necho \"\"\necho \"Using ${C2}${HISTORY_TEMPLATE}${CN}\"\n\n#######################################################################\n#                  Architecture Specific Variables\n#######################################################################\n\n@ MODEL_NPES = $NX * $NY\n\n# Calculate OSERVER nodes based on recommended algorithm\nif ( $DO_IOS == TRUE ) then\n\n   # In the calculations below, the weird bc-awk command is to round up the floating point calcs\n\n   # First we calculate the number of model nodes\n   set NUM_MODEL_NODES=`echo \"scale=6;($MODEL_NPES / $NCPUS_PER_NODE)\" | bc | awk 'function ceil(x, y){y=int(x); return(x>y?y+1:y)} {print ceil($1)}'`\n\n   # Next the number of frontend PEs is 10% of the model PEs\n   set NUM_FRONTEND_PES=`echo \"scale=6;($MODEL_NPES * 0.1)\" | bc | awk 'function ceil(x, y){y=int(x); return(x>y?y+1:y)} {print ceil($1)}'`\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file3 (gcm_run.txt)\nRelevance: 0.1983\nContent: cd $SCRDIR\n/bin/rm -rf *\ncp -f  $EXPDIR/RC/* .\ncp     $EXPDIR/cap_restart .\ncp     $EXPDIR/linkbcs .\nif ($GIGATRAJ != \"\") then\n   cp   $EXPDIR/$GIGATRAJ .\nendif\ncp -f  $HOMDIR/*.rc .\ncp -f  $HOMDIR/*.nml .\ncp -f  $HOMDIR/*.yaml .\ncp     $GEOSBIN/bundleParser.py .\n\ncp -f  $HOMDIR/RC.ww3/mod_def.* .\ncp -f  $HOMDIR/RC.ww3/ww3*.nml .\n\ncat fvcore_layout.rc >> input.nml\nif (-z input.nml) then\n   echo \"try cat for input.nml again\"\n   cat fvcore_layout.rc >> input.nml\nendif\nif (-z input.nml) then\n   echo \"input.nml is zero-length\"\n   exit 0\nendif\n\n{{ MOM6 }}cp -f  $HOMDIR/MOM_input .\n{{ MOM6 }}cp -f  $HOMDIR/MOM_override .\n{{ CICE6 }}cp -f  $HOMDIR/ice_in .\n\nif( $GCMEMIP == TRUE ) then\n    cp -f  $EXPDIR/restarts/$RSTDATE/cap_restart .\n    cp -f  $EXPDIR/restarts/$RSTDATE/CAP.rc .\nendif\n\nset END_DATE  = `grep '^\\s*END_DATE:'     CAP.rc | cut -d: -f2`\nset NUM_SGMT  = `grep '^\\s*NUM_SGMT:'     CAP.rc | cut -d: -f2`\nset FSEGMENT  = `grep '^\\s*FCST_SEGMENT:' CAP.rc | cut -d: -f2`\nset USE_SHMEM = `grep '^\\s*USE_SHMEM:'    CAP.rc | cut -d: -f2`\n\n#######################################################################\n#              Create HISTORY Collection Directories\n#######################################################################\n\nset collections = ''\nforeach line (\"`cat HISTORY.rc`\")\n   set firstword  = `echo $line | awk '{print $1}'`\n   set firstchar  = `echo $firstword | cut -c1`\n   set secondword = `echo $line | awk '{print $2}'`\n\n   if ( $firstword == \"::\" ) goto done\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file4 (gcm_setup.txt)\nRelevance: 0.1926\nContent: s/{{ INTERPOLATE_SST }}/$INTERPOLATE_SST/g\ns/{{ HIST_IM }}/$HIST_IM/g\ns/{{ HIST_JM }}/$HIST_JM/g\ns/{{ CLIM_IM }}/$CLIM_IM/g\ns/{{ CLIM_JM }}/$CLIM_JM/g\n\ns/{{ ISCCP_SATSIM }}/1/g\ns/{{ MODIS_SATSIM }}/0/g\ns/{{ RADAR_SATSIM }}/0/g\ns/{{ LIDAR_SATSIM }}/0/g\ns/{{ MISR_SATSIM }}/0/g\ns/{{ SATSIM }}/0/g\n\ns/{{ USE_SKIN_LAYER }}/1/g\ns/{{ ANALYZE_TS }}/0/g\n\ns/{{ LSM_CHOICE }}/$LSM_CHOICE/g\n\ns/{{ MP_TURN_OFF_WSUB_EXTDATA }}/$MP_TURN_OFF_WSUB_EXTDATA/g\n\ns?{{ BACM_1M_ }}?$BACM_1M_?g\ns?{{ GFDL_1M_ }}?$GFDL_1M_?g\ns?{{ MGB2_2M_ }}?$MGB2_2M_?g\n\ns?{{ PRELOAD_COMMAND }}?$PRELOAD_COMMAND?g\ns?{{ LD_LIBRARY_PATH_CMD }}?$LD_LIBRARY_PATH_CMD?g\ns?{{'{'}}{{LD_LIBRARY_PATH_CMD}}{{'}'}}?\\{$LD_LIBRARY_PATH_CMD\\}?g\ns?{{ RUN_CMD }}?$RUN_CMD?g\n\ns?{{ MODELATM }}?$MODELATM?g\ns?{{ USE_DATA_ATM4OCN }}?$USE_DATA_ATM4OCN?g\n\nEOF\n\n# Added FV3/GFDL-MP Specific Parameters\n# -------------------------------------\n\ncat >> $HOMDIR/sedfile << EOF\n\ns?{{ FV_SCHMIDT }}?$SCHMIDT?g\ns?{{ FV_STRETCH_FAC }}?$STRETCH_FAC?g\ns?{{ FV_TARGET_LON }}?$TARGET_LON?g\ns?{{ FV_TARGET_LAT }}?$TARGET_LAT?g\n\nEOF\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file5 (gcm_run.txt)\nRelevance: 0.1919\nContent: {{ SINGULARITY_BUILD }} #######################################################################\n{{ SINGULARITY_BUILD }} #             Settings for Singularity - EXPERIMENTAL\n{{ SINGULARITY_BUILD }} #######################################################################\n{{ SINGULARITY_BUILD }}\n{{ SINGULARITY_BUILD }} # Based on work on discover, to run you need to load the same compiler\n{{ SINGULARITY_BUILD }} # and MPI to match those in the container. For example, if your container was\n{{ SINGULARITY_BUILD }} # built with:\n{{ SINGULARITY_BUILD }} #   GNU 11.2.0\n{{ SINGULARITY_BUILD }} #   Intel Fortran 2021.6.0 (aka Intel oneAPI 2022.1.0)\n{{ SINGULARITY_BUILD }} #   Intel MPI 2021.6.0 (aka Intel oneAPI 2022.1.0)\n{{ SINGULARITY_BUILD }} # then you would need to load:\n{{ SINGULARITY_BUILD }} #   source /usr/share/modules/init/csh\n{{ SINGULARITY_BUILD }} #   module purge\n{{ SINGULARITY_BUILD }} #   module load comp/gcc/11.2.0\n{{ SINGULARITY_BUILD }} #   module load comp/intel/2021.6.0\n{{ SINGULARITY_BUILD }} #   module load mpi/impi/2021.6.0\n{{ SINGULARITY_BUILD }} #\n{{ SINGULARITY_BUILD }} # And then also append ${GEOSDIR}/lib to LD_LIBRARY_PATH\n{{ SINGULARITY_BUILD }} #   setenv LD_LIBRARY_PATH ${LD_LIBRARY_PATH}:${GEOSDIR}/lib\n{{ SINGULARITY_BUILD }} #\n{{ SINGULARITY_BUILD }} # For now we use the fact that on discover we can source g5_modules\n{{ SINGULARITY_BUILD }} #\n{{ SINGULARITY_BUILD }} # If you are using singularity, set the path to the singularity sandbox here\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file6 (gcm_run.txt)\nRelevance: 0.1884\nContent: {{ GCMRUN_CATCHCN }}set LSM_CHOICE = `grep LSM_CHOICE:  AGCM.rc | cut -d':' -f2`\n{{ GCMRUN_CATCHCN }}if ($LSM_CHOICE == 2) then\n{{ GCMRUN_CATCHCN }}  grep -v \"'CNFROOTC'\" HISTORY.rc > Hist_tmp.rc && mv Hist_tmp.rc HISTORY.rc\n{{ GCMRUN_CATCHCN }}endif\n#######################################################################\n#                  Setup executable\n#######################################################################\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file7 (gcm_setup.txt)\nRelevance: 0.1874\nContent: #######################################################################\n#                        Determine site\n#######################################################################\n\nif ($SINGULARITY_RUN_SITE == \"\") then\n   setenv SITE `awk '{print $2}' $ETCDIR/SITE.rc`\nelse\n   setenv SITE $SINGULARITY_RUN_SITE\nendif\n\n#######################################################################\n#                 Test for Compiler and MPI Setup\n#######################################################################\n\n# Get MPI stack from CMake\nset MPI_STACK = @MPI_STACK@\n\n#######################################################################\n#               Enter Experiment Specific Run Parameters\n#######################################################################\n\necho\necho \"Enter the ${C1}Experiment ID${CN}:\"\nset EXPID = $<\n\nDESC:\necho \"Enter a 1-line ${C1}Experiment Description${CN}:\"\nset EXPTMP =  `echo $<`\nif( $#EXPTMP == 0 ) goto DESC\nset EXPDSC =  $EXPTMP[1]\nforeach WORD ($EXPTMP)\nif( $WORD !=  $EXPDSC ) set EXPDSC = `echo ${EXPDSC}_${WORD}`\nend\n\nGEOSTAG:\nset GEOSTAG = `cat ${ETCDIR}/.AGCM_VERSION`\n\n#######################################################################\n#            Test to see if you want to CLONE old experiment\n#######################################################################\n\n---\nFile: gcm_run.txt\nAnchor: \\ue202turn0file8 (gcm_run.txt)\nRelevance: 0.1873\nContent: # Modify GAAS_GridComp_ExtData and Link REPLAY files\n     # ---------------------------------------------\n     /bin/mv -f GAAS_GridComp_ExtData.yaml GAAS_GridComp_ExtData.yaml.tmpl\n     cat GAAS_GridComp_ExtData.yaml.tmpl | sed -e \"s?das.aod_?chem/Y%y4/M%m2/${ANA_EXPID}.aod_?g\" > GAAS_GridComp_ExtData.yaml\n\n     /bin/mv -f GAAS_GridComp_ExtData.rc GAAS_GridComp_ExtData.rc.tmpl\n     cat GAAS_GridComp_ExtData.rc.tmpl | sed -e \"s?das.aod_?chem/Y%y4/M%m2/${ANA_EXPID}.aod_?g\" > GAAS_GridComp_ExtData.rc\n\n     /bin/ln -sf ${ANA_LOCATION}/chem .\n     /bin/ln -sf ${ANA_LOCATION}/${REPLAY_FILE_TYPE} .\n     /bin/ln -sf ${ANA_LOCATION}/${REPLAY_FILE09_TYPE} .\n\nendif\n\n---\nFile: gcm_setup.txt\nAnchor: \\ue202turn0file9 (gcm_setup.txt)\nRelevance: 0.1865\nContent: s?{{ OGCM_IS_FCST }}?$OGCM_IS_FCST?g\ns^{{ BOOT }}^YES^g\ns^{{ BCSRES }}^$BCSRES^g\ns^{{ OCEANtag }}^$OCEAN_RES^g\ns^{{ ATMOStag }}^$ATMOS_RES^g\ns^{{ RES_DATELINE }}^$RES_DATELINE^g\ns^{{ TILEDATA }}^$TILEDATA^g\ns^{{ TILEBIN }}^$TILEBIN^g\ns/{{ DT }}/$DT/g\ns/{{ CONV_DT }}/$CONV_DT/g\ns/{{ CHEM_DT }}/$CHEM_DT/g\ns/{{ SOLAR_DT }}/$SOLAR_DT/g\ns/{{ IRRAD_DT }}/$IRRAD_DT/g\ns/{{ OCEAN_DT }}/$OCEAN_DT/g\ns/{{ NX }}/$NX/g\ns/{{ NY }}/$NY/g\ns/{{ USE_SHMEM }}/$USE_SHMEM/g\ns/{{ USE_IOSERVER }}/$USE_IOSERVER/g\ns/{{ NUM_OSERVER_NODES }}/$NUM_OSERVER_NODES/g\ns/{{ NUM_BACKEND_PES }}/$NUM_BACKEND_PES/g\ns/{{ RESTART_BY_OSERVER }}/$RESTART_BY_OSERVER/g\ns#{{ SEVERAL_TRIES }}#$SEVERAL_TRIES#g\ns/{{ NCPUS_PER_NODE }}/$NCPUS_PER_NODE/g\ns/{{ NUM_READERS }}/$NUM_READERS/g\ns/{{ NUM_WRITERS }}/$NUM_WRITERS/g\ns/{{ LATLON_AGCM }}/$LATLON_AGCM/g\ns?{{ LATLON_OGCM }}?$LATLON_OGCM?g\ns/{{ CUBE_AGCM }}/$CUBE_AGCM/g\ns?{{ CUBE_OGCM }}?$CUBE_OGCM?g\ns/{{ GRID_TYPE }}/$GRID_TYPE/g\ns/{{ AGCM_NF }}/$AGCM_NF/g\ns/{{ AGCM_IM }}/$AGCM_IM/g\ns/{{ AGCM_JM }}/$AGCM_JM/g\ns/{{ AGCM_LM }}/$AGCM_LM/g\ns/{{ OGCM_IM }}/$OGCM_IM/g\ns/{{ OGCM_JM }}/$OGCM_JM/g\ns/{{ OGCM_LM }}/$OGCM_LM/g\ns/{{ OGCM_NF }}/$OGCM_NF/g\ns/{{ OGCM_GRID_TYPE }}/$OGCM_GRID_TYPE/g\ns/{{ BEG_DATE }}/${BEG_DATE}/g\ns/{{ END_DATE }}/${END_DATE}/g\ns/{{ JOB_SGMT }}/${JOB_SGMT}/g\ns/{{ NUM_SGMT }}/${NUM_SGMT}/g\n\ns/{{ CONUS }}/${CONUS}/g\ns/{{ CONVPAR_OPTION }}/${CONVPAR_OPTION}/g\ns/{{ STRETCH_FACTOR }}/${STRETCH_FACTOR}/g\n"}}


**ChatGSFC**
Excellent! Let me address each of these questions with concrete implementations:

## 1. Default Override Documentation - YES

Here's a good way to implement comprehensive provenance tracking:

```python
# default_manager.py (enhanced with documentation)

class DefaultManager:
    """Manages defaults with full provenance tracking"""
    
    def __init__(self, registry_manager: RegistryManager):
        self.registry = registry_manager
        self.component_defaults = {}
        self.community_defaults = {}
        self.user_config = {}
        
        # NEW: Track provenance for each value
        self.provenance = {}  # key -> source info
    
    def get_default(self, key: str, 
                    question_default: Any = None,
                    component: Optional[str] = None) -> Any:
        """Get default with provenance tracking"""
        
        # Check each source in priority order
        if key in self.user_config:
            self._record_provenance(key, 'user_config', self.user_config[key])
            return self.user_config[key]
        
        if key in self.community_defaults:
            self._record_provenance(key, 'community', self.community_defaults[key])
            return self.community_defaults[key]
        
        if question_default is not None:
            self._record_provenance(key, 'question', question_default)
            return question_default
        
        if component and component in self.component_defaults:
            comp_defaults = self.component_defaults[component]
            if key in comp_defaults:
                self._record_provenance(key, f'component:{component}', comp_defaults[key])
                return comp_defaults[key]
        
        self._record_provenance(key, 'none', None)
        return None
    
    def _record_provenance(self, key: str, source: str, value: Any):
        """Record where a value came from"""
        self.provenance[key] = {
            'source': source,
            'value': value,
            'timestamp': datetime.now().isoformat()
        }
    
    def get_provenance_report(self) -> Dict[str, Any]:
        """Generate complete provenance report"""
        return {
            'defaults_provenance': self.provenance.copy(),
            'sources_loaded': {
                'component_defaults': list(self.component_defaults.keys()),
                'community_defaults': bool(self.community_defaults),
                'user_config': bool(self.user_config),
            }
        }
```

### Enhanced Configuration Output with Provenance

```yaml
# experiment_config.yaml (with provenance metadata)

_provenance:
  # Track where each value came from
  experiment.name:
    value: coupled_historical_test_001
    source: user_input
    question_id: experiment_name
    timestamp: "2026-01-10T14:32:15"
  
  mom6.grid.choice:
    value: 1deg
    source: user_input
    question_id: mom6_grid_choice
    timestamp: "2026-01-10T14:35:42"
  
  mom6.physics.mixing_scheme:
    value: KPP
    source: question_default
    question_id: mom6_mixing_scheme
    default_from: "components/ocean/mom6/wizard_defaults.yaml"
    user_accepted_default: true
    timestamp: "2026-01-10T14:36:10"
  
  mom6.grid.nx:
    value: 360
    source: grid_catalog
    catalog: "mom6_grid_catalog.yaml"
    grid_choice: 1deg
    derived: true
    timestamp: "2026-01-10T14:35:42"
  
  output.frequency:
    value: monthly
    source: community_default
    community: climate
    override_of: daily  # Question default was 'daily'
    timestamp: "2026-01-10T14:32:00"
  
  cice6.ice.categories:
    value: 5
    source: component_default
    component: cice6
    user_accepted_default: true
    timestamp: "2026-01-10T14:36:45"

# Actual configuration follows...
experiment:
  name: coupled_historical_test_001
  # ...
```

### Provenance Report Generator

```python
# generate_provenance_report.py

def generate_provenance_report(config_file: Path) -> str:
    """Generate human-readable provenance report"""
    
    with open(config_file) as f:
        config = yaml.safe_load(f)
    
    provenance = config.get('_provenance', {})
    
    report = []
    report.append("=" * 70)
    report.append("Configuration Provenance Report")
    report.append("=" * 70)
    report.append("")
    
    # Group by source
    by_source = {}
    for key, info in provenance.items():
        source = info['source']
        by_source.setdefault(source, []).append((key, info))
    
    # Report by source
    for source in ['user_input', 'community_default', 'question_default', 
                   'grid_catalog', 'component_default']:
        if source in by_source:
            report.append(f"\n{source.upper().replace('_', ' ')}:")
            report.append("-" * 70)
            
            for key, info in sorted(by_source[source]):
                value = info['value']
                report.append(f"  {key}: {value}")
                
                # Add context
                if 'override_of' in info:
                    report.append(f"    (overrides: {info['override_of']})")
                if 'derived' in info and info['derived']:
                    report.append(f"    (derived from: {info.get('grid_choice', 'N/A')})")
                if info.get('user_accepted_default'):
                    report.append(f"    (user accepted default)")
    
    report.append("\n" + "=" * 70)
    
    # Summary statistics
    total = len(provenance)
    user_choices = len([p for p in provenance.values() if p['source'] == 'user_input'])
    defaults_used = total - user_choices
    
    report.append(f"\nSummary:")
    report.append(f"  Total parameters: {total}")
    report.append(f"  User choices: {user_choices}")
    report.append(f"  Defaults accepted: {defaults_used}")
    report.append(f"  Default acceptance rate: {defaults_used/total*100:.1f}%")
    
    return "\n".join(report)
```

### Display During Wizard

```python
# wizard.py (enhanced to show provenance)

class ConfigWizard:
    
    def ask_question(self, question: Dict, component: Optional[str] = None) -> Any:
        """Ask question and track provenance"""
        
        qid = question['id']
        default_value = self.default_manager.get_default(
            qid, 
            question_default=question.get('default'),
            component=component
        )
        
        # Get provenance info for display
        if default_value is not None:
            prov = self.default_manager.provenance.get(qid, {})
            source = prov.get('source', 'unknown')
            
            # Show user where default comes from
            source_display = {
                'component_default': f"[Component default: {component}]",
                'community': f"[Community default: {self.community}]",
                'question': "[Question default]",
                'user_config': "[From your previous config]"
            }
            
            default_label = f"{default_value} {source_display.get(source, '')}"
        else:
            default_label = None
        
        # Ask with enhanced prompt
        answer = questionary.text(
            question['prompt'],
            default=str(default_value) if default_value is not None else "",
        ).ask()
        
        # Record whether user changed the default
        if default_value is not None and answer == str(default_value):
            self.default_manager._record_provenance(
                qid, 
                self.default_manager.provenance[qid]['source'],
                value=default_value,
                extra={'user_accepted_default': True}
            )
        else:
            self.default_manager._record_provenance(
                qid,
                'user_input',
                value=answer,
                extra={'overrode_default': default_value}
            )
        
        return answer
    
    def show_provenance_summary(self):
        """Show summary at end of wizard"""
        print("\n" + "=" * 70)
        print("Configuration Summary")
        print("=" * 70)
        
        prov = self.default_manager.provenance
        
        user_choices = [k for k, v in prov.items() if v['source'] == 'user_input']
        defaults = [k for k, v in prov.items() if v['source'] != 'user_input']
        
        print(f"\nYou made {len(user_choices)} choices:")
        for key in user_choices[:5]:  # Show first 5
            print(f"  • {key}: {prov[key]['value']}")
        if len(user_choices) > 5:
            print(f"  ... and {len(user_choices) - 5} more")
        
        print(f"\nAccepted {len(defaults)} defaults:")
        for key in defaults[:5]:
            source = prov[key]['source']
            print(f"  • {key}: {prov[key]['value']} (from {source})")
        if len(defaults) > 5:
            print(f"  ... and {len(defaults) - 5} more")
        
        print("\n" + "=" * 70)
```

### Provenance in Generated Files

```yaml
# config/mom6_metadata.yaml

component: mom6
component_type: ocean

configuration_provenance:
  grid.choice:
    value: 1deg
    source: user_input
    question_id: mom6_grid_choice
    
  grid.nx:
    value: 360
    source: derived
    derived_from: grid.choice
    catalog: mom6_grid_catalog.yaml
    
  physics.mixing_scheme:
    value: KPP
    source: question_default
    user_accepted: true
    
  timestep.ocean:
    value: 3600
    source: grid_catalog
    synchronized_with: coupling.heartbeat_dt

# Track what defaults were available but not used
available_defaults:
  - parameter: physics.use_tides
    default_value: false
    source: component_default
    user_choice: false
    outcome: accepted_default
```

---

## 2. Interactive vs Batch - Understood

The wizard is **interactive only**. For batch/automated workflows:

```python
# For batch/automation, skip the wizard entirely
# Users create YAML configs directly or programmatically

# Example: Generate config programmatically
def create_config_programmatically():
    """For batch workflows, build config directly"""
    
    config = {
        'experiment': {
            'name': f'sensitivity_run_{parameter_value}',
            'description': f'Sensitivity test with param={parameter_value}'
        },
        'components': {
            'atmosphere': 'geos_agcm',
            'ocean': 'mom6',
            'ice': 'cice6',
        },
        'geos_agcm': {
            'resolution': 'C96',
            'vertical_levels': 72,
        },
        'mom6': {
            'grid': {'choice': '1deg'},
            'physics': {'mixing_scheme': 'KPP'},
        },
        # ... rest of config
    }
    
    with open('batch_config.yaml', 'w') as f:
        yaml.dump(config, f)
    
    return 'batch_config.yaml'

# Then use directly
config_file = create_config_programmatically()
subprocess.run(['python', 'make_experiment.py', config_file])
```

**Design decision confirmed:** Wizard is for humans; batch users write configs directly or use templates.

---

## 3. Default Validation - Defer to Later Phase

Agreed - this can be added later. Here's how to prepare for it:

```python
# default_manager.py (with validation hooks for future)

class DefaultManager:
    
    def __init__(self, registry_manager, validate_defaults=False):
        self.validate_defaults = validate_defaults
        # ... rest of init
    
    def load_component_defaults(self, component: str):
        """Load with optional validation"""
        defaults_path = self.registry.resolve_path(defaults_path_spec)
        
        with open(defaults_path) as f:
            defaults = yaml.safe_load(f)
        
        # FUTURE: Validate defaults if enabled
        if self.validate_defaults:
            self._validate_defaults(component, defaults)
        
        self.component_defaults[component] = defaults
    
    def _validate_defaults(self, component: str, defaults: Dict):
        """
        Validate that defaults are sensible
        
        TODO: Implement in future phase
        - Check types match question definitions
        - Check values are in valid ranges
        - Check required parameters are present
        """
        pass  # Placeholder for future implementation
```

**For now:** Assume defaults are correct. Add validation later when you have real-world usage patterns.

---

## 4. Conflict Resolution - Community Wins

Confirmed priority order:

```python
# default_manager.py (clarified priority)

class DefaultManager:
    """
    Default resolution with CLEAR priority:
    
    1. User Config (highest priority) ← User's explicit choices
    2. Community Defaults            ← Community standards/policies
    3. Question Defaults             ← Question-level suggestions
    4. Component Defaults            ← Component technical defaults
    """
    
    def get_default(self, key: str, 
                    question_default: Any = None,
                    component: Optional[str] = None) -> Any:
        """
        Get default value with priority resolution
        
        Priority: User > Community > Question > Component
        """
        # 1. Highest: User's previous config
        if key in self.user_config:
            return self.user_config[key]
        
        # 2. Community defaults (OVERRIDE component defaults)
        if key in self.community_defaults:
            return self.community_defaults[key]
        
        # 3. Question-level default
        if question_default is not None:
            return question_default
        
        # 4. Lowest: Component defaults
        if component and component in self.component_defaults:
            comp_defaults = self.component_defaults[component]
            if key in comp_defaults:
                return comp_defaults[key]
        
        return None
```

### Example of Community Override

```yaml
# component_defaults/mom6_defaults.yaml
# MOM6 technical defaults
mom6_vertical_levels: 75
mom6_mixing_scheme: KPP
mom6_timestep: 3600
```

```yaml
# communities/climate/defaults.yaml
# Climate community standards
mom6_vertical_levels: 50  # Community prefers 50 for climate runs
mom6_timestep: 7200        # Longer timestep for efficiency
output_frequency: monthly  # Climate standard
```

**Result:** Climate users get 50 levels and 7200s timestep by default, but can still override in wizard.

### Component Still Validates

```python
# components/ocean/mom6/config_handler.py

def validate_configuration(self) -> List[str]:
    """Components validate for consistency regardless of source"""
    errors = []
    
    # Check that values are sensible, even if from community
    timestep = self.get_config('timestep.ocean')
    if timestep and timestep > 14400:
        errors.append(
            f"WARNING: Ocean timestep {timestep}s is very large. "
            f"Recommended maximum: 7200s. Stability not guaranteed."
        )
    
    vertical_levels = self.get_config('grid.nz')
    if vertical_levels and vertical_levels < 30:
        errors.append(
            f"ERROR: MOM6 requires at least 30 vertical levels. "
            f"Got: {vertical_levels}"
        )
    
    return errors
```

**Key principle:** Community can set defaults, but component validates for physical/technical constraints.

---

## Putting It All Together

### Enhanced Wizard with All Features

```python
#!/usr/bin/env python3
# wizard.py (complete with provenance and clarified priorities)

import yaml
import questionary
from pathlib import Path
from typing import Dict, Any, Optional
from datetime import datetime

class ConfigWizard:
    """Enhanced wizard with provenance tracking"""
    
    def __init__(self, 
                 question_dir: str = "questions",
                 registry_file: str = "registry.yaml"):
        self.question_dir = Path(question_dir)
        self.registry_manager = RegistryManager(registry_file)
        self.answers = {}
        
        # Enhanced default manager with provenance
        self.default_manager = DefaultManager(self.registry_manager)
        
        self.community = None
        self.session_metadata = {
            'started_at': datetime.now().isoformat(),
            'wizard_version': '1.0',
        }
    
    def run_questionnaire(self, 
                         base_questions: str = "base_questions.yaml",
                         community: Optional[str] = None,
                         base_config: Optional[str] = None) -> Dict:
        """Run questionnaire with provenance tracking"""
        
        print("=" * 70)
        print("Earth System Model Configuration Wizard")
        print("=" * 70)
        print()
        
        # Load defaults in priority order
        if base_config:
            print(f"Loading base configuration: {base_config}")
            self.default_manager.load_user_config(base_config)
        
        if community:
            self.community = community
            print(f"Loading community defaults: {community}")
            self.default_manager.load_community_defaults(community)
        
        print()
        
        # Process questions
        self._process_question_file(base_questions)
        
        # Show summary
        self.show_provenance_summary()
        
        return self.answers
    
    def save_config(self, output_file: str):
        """Save config with complete provenance metadata"""
        
        # Build hierarchical config
        hierarchical = self._build_hierarchical_config()
        
        # Add provenance metadata
        config_with_provenance = {
            '_metadata': {
                'created_at': datetime.now().isoformat(),
                'wizard_version': self.session_metadata['wizard_version'],
                'community': self.community,
                'total_questions': len(self.answers),
            },
            '_provenance': self.default_manager.get_provenance_report(),
            **hierarchical
        }
        
        with open(output_file, 'w') as f:
            yaml.dump(config_with_provenance, f, 
                     default_flow_style=False, sort_keys=False)
        
        print(f"\n✓ Configuration saved to: {output_file}")
        print(f"  Total parameters: {len(self.answers)}")
        
        # Optionally save provenance report
        report_file = Path(output_file).with_suffix('.provenance.txt')
        with open(report_file, 'w') as f:
            f.write(generate_provenance_report(Path(output_file)))
        
        print(f"  Provenance report: {report_file}")
    
    def show_provenance_summary(self):
        """Show provenance summary at end of wizard"""
        print("\n" + "=" * 70)
        print("Configuration Summary")
        print("=" * 70)
        
        prov = self.default_manager.provenance
        
        # Count by source
        sources = {}
        for key, info in prov.items():
            source = info['source']
            sources[source] = sources.get(source, 0) + 1
        
        print(f"\nParameter sources:")
        source_labels = {
            'user_input': 'Your choices',
            'community': f'Community defaults ({self.community})',
            'question': 'Question defaults',
            'component': 'Component defaults',
            'grid_catalog': 'Grid catalog (derived)',
        }
        
        for source, count in sorted(sources.items(), key=lambda x: -x[1]):
            label = source_labels.get(source, source)
            print(f"  {label}: {count}")
        
        # Show which defaults were overridden
        overridden = [k for k, v in prov.items() 
                     if 'override_of' in v.get('extra', {})]
        
        if overridden:
            print(f"\n{len(overridden)} community/question defaults were overridden")
        
        print("\n" + "=" * 70)
```

### Example Output

```
====================================================================
Configuration Summary
====================================================================

Parameter sources:
  Grid catalog (derived): 12
  Your choices: 8
  Community defaults (climate): 5
  Question defaults: 3
  Component defaults: 2

2 community/question defaults were overridden

✓ Configuration saved to: my_climate_run.yaml
  Total parameters: 30
  Provenance report: my_climate_run.provenance.txt

====================================================================
```

### Provenance Report Example

```
======================================================================
Configuration Provenance Report
======================================================================

USER INPUT:
----------------------------------------------------------------------
  experiment.name: coupled_historical_test_001
  experiment.type: historical
  mom6.grid.choice: 1deg
  mom6.physics.mixing_scheme: KPP
    (overrides: EPBL)
  output.frequency: daily
    (overrides: monthly)

COMMUNITY DEFAULT:
----------------------------------------------------------------------
  project.account: s1234
  output.diagnostic_level: standard
  system.cores_per_node: 48

GRID CATALOG (DERIVED):
----------------------------------------------------------------------
  mom6.grid.nx: 360
    (derived from: 1deg)
  mom6.grid.ny: 200
    (derived from: 1deg)
  mom6.grid.layout: [18, 10]
    (derived from: 1deg)

QUESTION DEFAULT:
----------------------------------------------------------------------
  cice6.ice.categories: 5
    (user accepted default)
  cice6.snow.layers: 1
    (user accepted default)

COMPONENT DEFAULT:
----------------------------------------------------------------------
  mom6.coordinate.vertical: z_star
    (user accepted default)

======================================================================

Summary:
  Total parameters: 30
  User choices: 8
  Defaults accepted: 22
  Default acceptance rate: 73.3%
```

---

## Updated Configuration Manager

With all these clarifications, here's the complete configuration manager:

```python
# config_manager.py (complete implementation)

from typing import Dict, Any, Optional
from pathlib import Path
import yaml
from datetime import datetime

class ConfigurationManager:
    """
    Complete configuration management with provenance
    
    Priority (highest to lowest):
    1. User explicit choices
    2. Community defaults (override component)
    3. Question defaults
    4. Component defaults
    """
    
    def __init__(self, registry_file: str = "registry.yaml"):
        self.registry = RegistryManager(registry_file)
        self.defaults = DefaultManager(self.registry)
        self.validation_errors = []
    
    def load_all_defaults(self, 
                         community: Optional[str] = None,
                         base_config: Optional[str] = None):
        """Load all default sources"""
        
        # Load in priority order (lowest to highest)
        # Component defaults loaded on-demand when component is activated
        
        if community:
            self.defaults.load_community_defaults(community)
        
        if base_config:
            self.defaults.load_user_config(base_config)
    
    def get_value(self, key: str, 
                  question_default: Any = None,
                  component: Optional[str] = None,
                  required: bool = False) -> Any:
        """
        Get configuration value with full provenance tracking
        
        Args:
            key: Configuration key
            question_default: Default from question definition
            component: Component name (for component defaults)
            required: If True, raise error if not found
        
        Returns:
            Configuration value
        """
        value = self.defaults.get_default(key, question_default, component)
        
        if value is None and required:
            raise ConfigurationError(
                f"Required parameter '{key}' not found. "
                f"Must be provided by user, community, or component defaults."
            )
        
        return value
    
    def validate_all(self, component_handlers: Dict) -> bool:
        """
        Validate configuration including defaults
        
        Note: We validate AFTER defaults are applied,
        so community/component defaults must be valid.
        """
        all_valid = True
        
        for comp_id, handler in component_handlers.items():
            errors = handler.validate_configuration()
            
            if errors:
                print(f"  ✗ {comp_id}: Validation failed")
                for error in errors:
                    print(f"      {error}")
                all_valid = False
            else:
                print(f"  ✓ {comp_id}: valid")
        
        return all_valid
    
    def generate_provenance_report(self) -> Dict[str, Any]:
        """Generate complete provenance report"""
        return {
            'defaults_sources': self.defaults.get_provenance_report(),
            'validation_status': {
                'validated': len(self.validation_errors) == 0,
                'errors': self.validation_errors,
            },
            'summary': self._generate_summary_stats(),
        }
    
    def _generate_summary_stats(self) -> Dict[str, Any]:
        """Generate summary statistics"""
        prov = self.defaults.provenance
        
        by_source = {}
        for key, info in prov.items():
            source = info['source']
            by_source[source] = by_source.get(source, 0) + 1
        
        return {
            'total_parameters': len(prov),
            'by_source': by_source,
            'user_override_count': by_source.get('user_input', 0),
            'default_acceptance_rate': 
                (len(prov) - by_source.get('user_input', 0)) / len(prov) if prov else 0,
        }
```

---

## Summary of Decisions

| Question | Decision | Implementation |
|----------|----------|----------------|
| **1. Default override docs** | YES - track provenance | `_provenance` section in YAML + report generator |
| **2. Interactive vs batch** | Wizard is interactive only | Batch users write YAML directly or programmatically |
| **3. Default validation** | Defer to later phase | Add validation hooks but leave unimplemented for now |
| **4. Conflict resolution** | Community > Component | Confirmed in get_default() priority order |

These decisions are now incorporated into the design. The provenance tracking adds **transparency and reproducibility** without significant complexity.

Would you like me to update the comprehensive markdown document with these clarifications, or are we ready to move forward with implementation?


**User**
One problem with the provenance output you showed is that it makes it more difficult to access the primary values.  I.e., each item needs to drill down one level to get the "value".


**ChatGSFC**
You're absolutely right! The provenance should be **separate** from the actual configuration values. Here's a better approach:

## Improved Structure: Separate Provenance

```yaml
# experiment_config.yaml

# Clean, easy-to-access configuration
experiment:
  name: coupled_historical_test_001
  description: Testing coupled historical run
  type: historical

simulation:
  start_year: 1850
  end_year: 2014
  forcing_scenario: historical

components:
  atmosphere: geos_agcm
  ocean: mom6
  ice: cice6

mom6:
  grid:
    choice: 1deg
    nx: 360
    ny: 200
    nz: 50
  physics:
    mixing_scheme: KPP
    use_tides: false
  timestep:
    ocean: 3600

cice6:
  ice:
    categories: 5
  snow:
    layers: 1

output:
  frequency: monthly
  diagnostic_level: standard

# Provenance in separate section (doesn't interfere with access)
_metadata:
  created_at: "2026-01-10T14:32:15"
  created_by: username
  wizard_version: "1.0"
  community: climate

_provenance:
  # Flat list of parameter sources
  experiment.name:
    source: user_input
    timestamp: "2026-01-10T14:32:15"
  
  mom6.grid.choice:
    source: user_input
    timestamp: "2026-01-10T14:35:42"
  
  mom6.grid.nx:
    source: derived
    derived_from: mom6.grid.choice
    catalog: mom6_grid_catalog.yaml
  
  mom6.physics.mixing_scheme:
    source: question_default
    default_file: components/ocean/mom6/wizard_defaults.yaml
    user_accepted: true
  
  output.frequency:
    source: community_default
    community: climate
    overrode_question_default: daily
  
  cice6.ice.categories:
    source: component_default
    component: cice6
    user_accepted: true
```

Now access is clean:
```python
# Easy access to values
config['mom6']['grid']['nx']  # → 360
config['output']['frequency']  # → 'monthly'

# Provenance is separate
config['_provenance']['mom6.grid.nx']['source']  # → 'derived'
```

## Alternative: Separate Provenance File

Even better - keep provenance completely separate:

```yaml
# experiment_config.yaml (ONLY configuration, no provenance)

experiment:
  name: coupled_historical_test_001
  type: historical

simulation:
  start_year: 1850
  end_year: 2014

components:
  atmosphere: geos_agcm
  ocean: mom6
  ice: cice6

mom6:
  grid:
    choice: 1deg
    nx: 360
    ny: 200
  physics:
    mixing_scheme: KPP
  timestep:
    ocean: 3600

output:
  frequency: monthly
```

```yaml
# experiment_config.provenance.yaml (separate file)

metadata:
  config_file: experiment_config.yaml
  created_at: "2026-01-10T14:32:15"
  created_by: username
  wizard_version: "1.0"
  community: climate

provenance:
  experiment.name:
    value: coupled_historical_test_001
    source: user_input
    question_id: experiment_name
    timestamp: "2026-01-10T14:32:15"
  
  mom6.grid.choice:
    value: 1deg
    source: user_input
    question_id: mom6_grid_choice
    timestamp: "2026-01-10T14:35:42"
  
  mom6.grid.nx:
    value: 360
    source: derived
    derived_from: mom6.grid.choice
    catalog: mom6_grid_catalog.yaml
    timestamp: "2026-01-10T14:35:42"
  
  mom6.physics.mixing_scheme:
    value: KPP
    source: question_default
    default_file: components/ocean/mom6/wizard_defaults.yaml
    user_accepted: true
    timestamp: "2026-01-10T14:36:10"
  
  output.frequency:
    value: monthly
    source: community_default
    community: climate
    overrode_question_default: daily
    timestamp: "2026-01-10T14:32:00"

summary:
  total_parameters: 30
  user_choices: 8
  defaults_accepted: 22
  default_acceptance_rate: 0.733
  
  by_source:
    user_input: 8
    community_default: 5
    question_default: 7
    component_default: 4
    derived: 6
```

## Implementation

```python
# wizard.py (updated save method)

class ConfigWizard:
    
    def save_config(self, output_file: str, 
                    save_provenance: bool = True):
        """
        Save config with OPTIONAL separate provenance file
        
        Args:
            output_file: Where to save main config
            save_provenance: If True, also save .provenance.yaml
        """
        output_path = Path(output_file)
        
        # Build clean hierarchical config (NO provenance)
        hierarchical = self._build_hierarchical_config()
        
        # Add minimal metadata only
        config_with_metadata = {
            '_metadata': {
                'created_at': datetime.now().isoformat(),
                'created_by': os.environ.get('USER'),
                'wizard_version': '1.0',
                'community': self.community,
            },
            **hierarchical
        }
        
        # Save main config (clean)
        with open(output_path, 'w') as f:
            yaml.dump(config_with_metadata, f, 
                     default_flow_style=False, sort_keys=False)
        
        print(f"\n✓ Configuration saved to: {output_path}")
        
        # Save provenance separately
        if save_provenance:
            provenance_file = output_path.with_suffix('.provenance.yaml')
            self._save_provenance_file(provenance_file, output_path)
            print(f"  Provenance saved to: {provenance_file}")
    
    def _save_provenance_file(self, provenance_file: Path, config_file: Path):
        """Save complete provenance information"""
        
        provenance_data = {
            'metadata': {
                'config_file': str(config_file),
                'created_at': datetime.now().isoformat(),
                'created_by': os.environ.get('USER'),
                'wizard_version': '1.0',
                'community': self.community,
            },
            'provenance': self.default_manager.provenance,
            'summary': {
                'total_parameters': len(self.answers),
                'by_source': self._count_by_source(),
            },
            'defaults_loaded': {
                'community': list(self.default_manager.community_defaults.keys())[:10],
                'components': list(self.default_manager.component_defaults.keys()),
            }
        }
        
        with open(provenance_file, 'w') as f:
            yaml.dump(provenance_data, f, default_flow_style=False)
    
    def _count_by_source(self) -> Dict[str, int]:
        """Count parameters by source"""
        sources = {}
        for info in self.default_manager.provenance.values():
            source = info['source']
            sources[source] = sources.get(source, 0) + 1
        return sources
```

## Accessing Values

```python
# Reading the config is now clean and simple

with open('experiment_config.yaml') as f:
    config = yaml.safe_load(f)

# Direct access - no drilling through provenance
ocean_timestep = config['mom6']['timestep']['ocean']  # 3600
output_freq = config['output']['frequency']  # 'monthly'

# Provenance is optional, separate file
with open('experiment_config.provenance.yaml') as f:
    provenance = yaml.safe_load(f)

# Check where a value came from
source = provenance['provenance']['output.frequency']['source']  # 'community_default'
```

## Component Metadata Files

For component-specific metadata (including provenance for that component):

```yaml
# config/mom6_metadata.yaml

component: mom6
component_type: ocean

# Configuration (just the values)
configuration:
  grid:
    choice: 1deg
    nx: 360
    ny: 200
  physics:
    mixing_scheme: KPP

# Provenance for MOM6 parameters only
provenance:
  grid.choice:
    source: user_input
  grid.nx:
    source: derived
    derived_from: grid.choice
  physics.mixing_scheme:
    source: question_default
    user_accepted: true

# Resource requirements
resources:
  cores: 180
  memory_gb: 28.8
```

## Optional: Inline Comments

For a middle ground, use YAML comments:

```yaml
# experiment_config.yaml (with inline provenance comments)

experiment:
  name: coupled_historical_test_001  # user_input
  type: historical  # user_input

simulation:
  start_year: 1850  # derived from experiment.type
  end_year: 2014  # derived from experiment.type

mom6:
  grid:
    choice: 1deg  # user_input
    nx: 360  # derived from grid.choice (catalog)
    ny: 200  # derived from grid.choice (catalog)
  physics:
    mixing_scheme: KPP  # question_default (accepted)
  timestep:
    ocean: 3600  # grid_catalog

output:
  frequency: monthly  # community_default (overrode 'daily')
```

But this requires custom YAML writer to preserve comments.

---

## My Recommendation: Separate Provenance File

**Main config** (`experiment_config.yaml`):
- Clean, hierarchical
- Easy to read and access
- Can be edited by hand
- No clutter

**Provenance** (`.provenance.yaml`):
- Complete tracking
- Optional to read
- For debugging and reproducibility
- Not needed for day-to-day use

**Component metadata** (`mom6_metadata.yaml`, etc.):
- Per-component details
- Includes provenance for component params
- Resource calculations
- Validation results

This keeps the main config **clean and accessible** while still providing full traceability when needed.

Does this approach work better?


**User**
While separate files is cleaner,  I suspect it is better for my users to keep things in the same file for consistency.   I think I prefer just a separate provenance section as you indicated.


**ChatGSFC**
Perfect! That makes sense - keeping everything in one file is simpler for users and ensures provenance doesn't get separated from the config.

## Final Design: Single File with Separate Sections

```yaml
# experiment_config.yaml

# Metadata (minimal - who, when, what)
_metadata:
  created_at: "2026-01-10T14:32:15"
  created_by: username
  wizard_version: "1.0"
  community: climate

# Clean, hierarchical configuration - easy access
experiment:
  name: coupled_historical_test_001
  description: Testing coupled historical run
  type: historical

simulation:
  start_year: 1850
  end_year: 2014
  forcing_scenario: historical
  calendar: gregorian

project:
  account: s1234

components:
  atmosphere: geos_agcm
  ocean: mom6
  ice: cice6

geos_agcm:
  resolution: C96
  vertical_levels: 72
  microphysics: GFDL_1M

mom6:
  grid:
    choice: 1deg
    nx: 360
    ny: 200
    nz: 50
    layout: [18, 10]
  coordinate:
    vertical: z_star
  physics:
    mixing_scheme: KPP
    use_tides: false
  timestep:
    ocean: 3600
    thermodynamics: 3600

cice6:
  ice:
    categories: 5
  snow:
    layers: 1

output:
  frequency: monthly
  diagnostic_level: standard

system:
  cores_per_node: 48

# Provenance section - separate but in same file
_provenance:
  experiment.name:
    source: user_input
    question_id: experiment_name
  
  experiment.type:
    source: user_input
    question_id: experiment_type
  
  simulation.start_year:
    source: derived
    derived_from: experiment.type
    note: "Historical experiments start at 1850"
  
  mom6.grid.choice:
    source: user_input
    question_id: mom6_grid_choice
  
  mom6.grid.nx:
    source: grid_catalog
    derived_from: mom6.grid.choice
    catalog_file: mom6_grid_catalog.yaml
  
  mom6.physics.mixing_scheme:
    source: question_default
    default_file: components/ocean/mom6/wizard_defaults.yaml
    user_accepted: true
  
  output.frequency:
    source: community_default
    community: climate
    overrode: daily
    note: "Climate community standard is monthly output"
  
  cice6.ice.categories:
    source: component_default
    component: cice6
    user_accepted: true
```

## Implementation

```python
# wizard.py (clean save method)

class ConfigWizard:
    
    def save_config(self, output_file: str):
        """Save config with provenance in separate section"""
        
        # Build hierarchical config (clean)
        hierarchical = self._build_hierarchical_config()
        
        # Build complete file with metadata and provenance
        complete_config = {
            '_metadata': {
                'created_at': datetime.now().isoformat(),
                'created_by': os.environ.get('USER'),
                'wizard_version': '1.0',
                'community': self.community,
                'total_parameters': len(self.answers),
            },
            
            # Main configuration (clean, hierarchical)
            **hierarchical,
            
            # Provenance at the end (separate section)
            '_provenance': self._build_provenance_dict(),
        }
        
        with open(output_file, 'w') as f:
            yaml.dump(complete_config, f, 
                     default_flow_style=False, 
                     sort_keys=False)
        
        print(f"\n✓ Configuration saved to: {output_file}")
    
    def _build_provenance_dict(self) -> Dict[str, Any]:
        """Build provenance dictionary with dotted keys"""
        provenance_dict = {}
        
        for key, info in self.default_manager.provenance.items():
            # Use dotted notation for nested keys
            # e.g., 'mom6.grid.nx' not nested dict
            provenance_dict[key] = {
                'source': info['source'],
                **info.get('extra', {})
            }
        
        return provenance_dict
```

## Accessing Values

```python
# Code access is clean
with open('experiment_config.yaml') as f:
    config = yaml.safe_load(f)

# Access configuration values directly
ocean_nx = config['mom6']['grid']['nx']  # Clean!
output_freq = config['output']['frequency']  # Clean!

# Provenance is separate section (when needed)
if '_provenance' in config:
    source = config['_provenance']['mom6.grid.nx']['source']
    print(f"NX came from: {source}")
```

## Benefits

✅ **Clean value access** - No extra nesting  
✅ **Single file** - Config and provenance together  
✅ **Optional provenance** - Can ignore `_provenance` section if not needed  
✅ **Convention** - Underscore prefix marks metadata sections  
✅ **Parseable** - Standard YAML, no special handling needed  
✅ **Complete** - Full traceability when you want it  

This is similar to common patterns like:
- `.lock` files (Cargo.lock, package-lock.json)
- `.git` directories
- `_metadata` conventions in many systems

The underscore prefix signals "this is metadata, not primary data."

Does this structure work better for your needs?


**User**
yes


**ChatGSFC**
Excellent! We now have a complete, coherent design. Let me update my understanding:

## Confirmed Design Decisions

1. ✅ **Default override documentation**: YES - tracked in `_provenance` section of the same config file
2. ✅ **Interactive vs batch**: Wizard is human-only; batch users create YAML configs directly
3. ✅ **Default validation**: Deferred to later phase; can gain experience first
4. ✅ **Conflict resolution**: Community defaults override component defaults; components still validate for consistency
5. ✅ **Provenance storage**: Single file with separate `_provenance` section using flat keys (e.g., `mom6.grid.nx`)

## Configuration File Structure (Final)

```yaml
# experiment_config.yaml

_metadata:
  created_at: "2026-01-10T14:32:15"
  created_by: username
  wizard_version: "1.0"
  community: climate

# Clean hierarchical configuration
experiment:
  name: my_experiment
  # ...

mom6:
  grid:
    nx: 360
    # ...

# Provenance section (separate, doesn't interfere)
_provenance:
  mom6.grid.nx:
    source: grid_catalog
    derived_from: mom6.grid.choice
```

**Access:** `config['mom6']['grid']['nx']` ← Clean and direct

---

Is there anything else you'd like to refine in the design, or are you ready to move forward with implementation?


**User**
Thinking some more about the provenance section.   The schema you suggested is flat with each "ultimate" key being a separate entry.  Is there any advantage to using a more nested structure such is as used for the data section?


**ChatGSFC**
Good question! Let me think through the tradeoffs of flat vs nested for provenance:

## Option 1: Flat Keys (Current Design)

```yaml
_provenance:
  mom6.grid.nx:
    source: grid_catalog
    derived_from: mom6.grid.choice
  mom6.grid.ny:
    source: grid_catalog
    derived_from: mom6.grid.choice
  mom6.physics.mixing_scheme:
    source: question_default
  output.frequency:
    source: community_default
```

**Pros:**
- Easy to lookup provenance for specific parameter: `_provenance['mom6.grid.nx']`
- Flat iteration: `for key, prov in _provenance.items()`
- Grep-friendly: easy to search for specific parameter
- Clear mapping: each config path has one provenance entry

**Cons:**
- Duplicates the hierarchical structure as dotted strings
- Can't easily see all MOM6 provenance together
- Harder to programmatically process by component

## Option 2: Nested Structure (Mirrors Config)

```yaml
_provenance:
  mom6:
    grid:
      nx:
        source: grid_catalog
        derived_from: choice
      ny:
        source: grid_catalog
        derived_from: choice
      choice:
        source: user_input
    physics:
      mixing_scheme:
        source: question_default
  output:
    frequency:
      source: community_default
```

**Pros:**
- Mirrors the config structure exactly
- Easy to extract all provenance for one component
- Natural hierarchy
- Can process recursively alongside config

**Cons:**
- More verbose
- Harder to lookup specific parameter: `_provenance['mom6']['grid']['nx']` (same as config)
- Need recursive traversal for full iteration

## Option 3: Hybrid - Nested with Shortcuts

```yaml
_provenance:
  # Nested structure
  mom6:
    _component_source: component_default  # Component-level info
    grid:
      _derived_from: catalog  # Section-level info
      _catalog: mom6_grid_catalog.yaml
      nx:
        source: grid_catalog
      ny:
        source: grid_catalog
      choice:
        source: user_input
    physics:
      mixing_scheme:
        source: question_default
        user_accepted: true
  
  output:
    frequency:
      source: community_default
      overrode: daily
```

**Pros:**
- Can annotate at any level (component, section, parameter)
- Natural grouping
- Flexible granularity

**Cons:**
- More complex to process
- Mixed purposes (hierarchy + metadata)

## My Recommendation: Keep Flat (Option 1)

Here's why:

### 1. **Different Purpose Than Config**

Config is hierarchical because parameters are **logically grouped**.

Provenance is about **tracing individual values** - it's more like an index or lookup table.

### 2. **Easier Queries**

```python
# Flat - simple lookup
source = config['_provenance']['mom6.grid.nx']['source']

# Nested - same as config navigation
source = config['_provenance']['mom6']['grid']['nx']['source']
```

The flat version is actually clearer that you're looking up metadata, not accessing the value.

### 3. **Tool-Friendly**

```python
# Generate report - flat is simpler
for key, prov in config['_provenance'].items():
    print(f"{key}: {prov['source']}")

# vs nested - need recursive traversal
def print_provenance(prov_dict, prefix=''):
    for key, value in prov_dict.items():
        if isinstance(value, dict) and 'source' in value:
            print(f"{prefix}{key}: {value['source']}")
        elif isinstance(value, dict):
            print_provenance(value, prefix + key + '.')
```

### 4. **Consistency with Common Patterns**

Many systems use flat keys for metadata:

```yaml
# Git config
[user]
  name = "John Doe"
  
# But in .gitattributes (mapping), it's flat:
*.py    linguist-language=Python
docs/*  linguist-documentation
```

```yaml
# Python package metadata (pyproject.toml)
[tool.black]
line-length = 88

# But dependency locks are flat:
# package-name==version
```

### 5. **Clear Separation**

The underscore prefix + flat structure makes it **visually obvious** this is metadata, not configuration:

```yaml
# Easy to see these are different things:

mom6:          # Configuration - hierarchical
  grid:
    nx: 360

_provenance:   # Metadata - flat lookup
  mom6.grid.nx:
    source: catalog
```

## Final Recommendation

**Keep the flat structure** with dotted keys in `_provenance`:

```yaml
_provenance:
  mom6.grid.nx:
    source: grid_catalog
    derived_from: mom6.grid.choice
    catalog: mom6_grid_catalog.yaml
  
  mom6.physics.mixing_scheme:
    source: question_default
    default_file: components/ocean/mom6/wizard_defaults.yaml
    user_accepted: true
  
  output.frequency:
    source: community_default
    community: climate
    overrode: daily
```

This keeps:
- Configuration clean and hierarchical (for logical grouping)
- Provenance flat and indexed (for quick lookup)
- Clear visual separation (underscores, different structure)

**Does this reasoning make sense, or do you prefer the nested structure for provenance?**


**User**
yes - that is fine.


**ChatGSFC**
Perfect! We now have complete consensus on all the major design decisions.

## Complete Design Summary

**Configuration File Structure (Final):**

```yaml
# experiment_config.yaml

_metadata:
  created_at: "2026-01-10T14:32:15"
  created_by: username
  wizard_version: "1.0"
  community: climate

# Clean hierarchical configuration
experiment:
  name: my_experiment
  # ...

mom6:
  grid:
    choice: 1deg
    nx: 360
    ny: 200
  # ...

# Flat provenance section
_provenance:
  mom6.grid.nx:
    source: grid_catalog
    derived_from: mom6.grid.choice
  output.frequency:
    source: community_default
    overrode: daily
```

**Key Architectural Decisions:**
1. ✅ Component-based plugin system with registry
2. ✅ Hierarchical YAML configuration
3. ✅ Python questionary for wizard
4. ✅ Provenance tracked in `_provenance` section (flat keys, same file)
5. ✅ Wizard is interactive-only
6. ✅ Community defaults override component defaults
7. ✅ Modular setup steps (10+ separate procedures)
8. ✅ One master config → extracted component configs
9. ✅ Default validation deferred to later phase

---

You now have a complete, coherent design ready for implementation. The architecture is:
- **Flexible** - easy to add components
- **Maintainable** - modular, testable
- **Traceable** - full provenance
- **User-friendly** - clean configs, good UX
- **Backward compatible** - generates legacy formats

Good luck with the implementation! Let me know if you need help with any specific aspect as you build it out.


**User**
Can you provide an example implementation for link_boundary_conditions() for MOM6?


**ChatGSFC**
Absolutely! Let me provide a concrete implementation based on the patterns I saw in the legacy system.

```python
# components/ocean/mom6/config_handler.py

from pathlib import Path
from typing import Dict, Any, List
import shutil
import yaml

from component_interface import ComponentConfigHandler

class MOM6ConfigHandler(ComponentConfigHandler):
    """Configuration handler for MOM6 ocean model"""
    
    def link_boundary_conditions(self, input_dir: Path) -> None:
        """
        Link MOM6 boundary condition files
        
        MOM6 needs:
        1. Grid/topography files (grid_spec.nc, ocean_topog.nc)
        2. Initial conditions (if cold start)
        3. Forcing files (if not coupled)
        4. Tidal forcing data (if tides enabled)
        
        Args:
            input_dir: Target input directory for experiment
        """
        print(f"\n  Linking MOM6 boundary conditions...")
        
        # Get grid choice
        grid_choice = self.get_config('grid.choice')
        if not grid_choice:
            print("    ⚠ No MOM6 grid specified - skipping BC linking")
            return
        
        if grid_choice == 'custom':
            print("    ⚠ Custom grid - boundary conditions must be provided manually")
            print(f"      Place grid files in: {input_dir}/mom6_input/")
            return
        
        # Get grid parameters from catalog
        catalog = self._load_grid_catalog()
        if grid_choice not in catalog['grids']:
            print(f"    ✗ Unknown grid choice: {grid_choice}")
            return
        
        grid_info = catalog['grids'][grid_choice]
        
        # Determine BC base directory
        bc_base = self._get_bc_base_path()
        
        # MOM6 BC directory structure from legacy:
        # $COUPLEDIR/MOM6/${OGCM_IM}x${OGCM_JM}/
        ogcm_im = grid_info['IM']
        ogcm_jm = grid_info['JM']
        
        mom6_bc_source = bc_base / "MOM6" / f"{ogcm_im}x{ogcm_jm}"
        
        if not mom6_bc_source.exists():
            print(f"    ✗ MOM6 BC directory not found: {mom6_bc_source}")
            print(f"      Grid {grid_choice} ({ogcm_im}x{ogcm_jm}) may not be available")
            return
        
        # Create MOM6 input directory in experiment
        mom6_input_dir = input_dir / "mom6_input"
        mom6_input_dir.mkdir(exist_ok=True)
        
        # Link the entire BC directory or specific files
        self._link_grid_files(mom6_bc_source, mom6_input_dir, grid_info)
        self._link_initial_conditions(mom6_bc_source, mom6_input_dir, grid_info)
        
        # Optional: Link tidal forcing if enabled
        if self.get_config('physics.use_tides', False):
            self._link_tidal_forcing(bc_base, mom6_input_dir)
        
        # Link SST data for coupled runs (from legacy pattern)
        self._link_sst_data(bc_base, mom6_input_dir, ogcm_im, ogcm_jm)
        
        print(f"    ✓ MOM6 boundary conditions linked")
        print(f"      Source: {mom6_bc_source}")
        print(f"      Target: {mom6_input_dir}")
    
    def _get_bc_base_path(self) -> Path:
        """
        Get base path for boundary conditions
        
        Priority:
        1. User-specified path
        2. Community override
        3. System default
        """
        # Check user config
        bc_base = self.get_global_config('paths.boundary_conditions')
        
        if bc_base:
            return Path(bc_base)
        
        # Check site-specific defaults
        site = self.get_global_config('system.site', 'NCCS')
        
        if site == 'NCCS':
            return Path('/discover/nobackup/projects/gmao/ssd/aogcm/ocean_bcs')
        elif site == 'NAS':
            return Path('/nobackup/gmao_SIteam/ModelData/bcs_shared/make_bcs_inputs/ocean')
        else:
            # Default
            return Path('/discover/nobackup/projects/gmao/ssd/aogcm/ocean_bcs')
    
    def _link_grid_files(self, source_dir: Path, target_dir: Path, 
                         grid_info: Dict) -> None:
        """
        Link MOM6 grid and topography files
        
        Required files:
        - grid_spec.nc (grid definition)
        - ocean_topog.nc (bathymetry)
        - ocean_hgrid.nc (horizontal grid)
        - ocean_vgrid.nc (vertical grid)
        """
        required_files = [
            'grid_spec.nc',
            'ocean_topog.nc',
            'ocean_hgrid.nc',
        ]
        
        optional_files = [
            'ocean_vgrid.nc',
            'ocean_mosaic.nc',
        ]
        
        linked_count = 0
        
        # Link required files
        for filename in required_files:
            source_file = source_dir / filename
            target_file = target_dir / filename
            
            if source_file.exists():
                if target_file.exists():
                    target_file.unlink()
                target_file.symlink_to(source_file)
                linked_count += 1
            else:
                print(f"    ⚠ Required file not found: {filename}")
        
        # Link optional files
        for filename in optional_files:
            source_file = source_dir / filename
            target_file = target_dir / filename
            
            if source_file.exists():
                if target_file.exists():
                    target_file.unlink()
                target_file.symlink_to(source_file)
                linked_count += 1
        
        print(f"      • Linked {linked_count} grid files")
    
    def _link_initial_conditions(self, source_dir: Path, target_dir: Path,
                                 grid_info: Dict) -> None:
        """
        Link initial condition files for MOM6
        
        IC files needed for cold start:
        - ocean_temp_salt.res.nc (T/S initial conditions)
        - ocean_velocity.res.nc (U/V initial conditions)
        - ocean_sbc.res.nc (surface boundary conditions)
        
        For warm start, these come from restart files instead.
        """
        # Check if this is a cold start or warm start
        start_type = self.get_global_config('simulation.start_type', 'cold')
        
        if start_type == 'warm':
            # Warm start - will use restart files, not ICs
            print(f"      • Warm start - using restart files (no ICs needed)")
            return
        
        # Cold start - need initial conditions
        ic_subdir = source_dir / "INPUT"
        if not ic_subdir.exists():
            print(f"    ⚠ Initial conditions not found: {ic_subdir}")
            return
        
        ic_files = [
            'ocean_temp_salt.res.nc',
            'ocean_velocity.res.nc',
            'ocean_sbc.res.nc',
            'MOM.res.nc',
        ]
        
        linked_count = 0
        for filename in ic_files:
            source_file = ic_subdir / filename
            target_file = target_dir / filename
            
            if source_file.exists():
                if target_file.exists():
                    target_file.unlink()
                target_file.symlink_to(source_file)
                linked_count += 1
        
        if linked_count > 0:
            print(f"      • Linked {linked_count} initial condition files")
    
    def _link_tidal_forcing(self, bc_base: Path, target_dir: Path) -> None:
        """
        Link tidal forcing files if tides are enabled
        
        Tidal forcing includes:
        - Tidal elevation amplitudes/phases (M2, S2, K1, O1, etc.)
        - Self-attraction and loading (SAL) files
        """
        tidal_dir = bc_base / "tides"
        
        if not tidal_dir.exists():
            print(f"    ⚠ Tidal forcing directory not found: {tidal_dir}")
            return
        
        # Create tides subdirectory
        tides_target = target_dir / "tides"
        tides_target.mkdir(exist_ok=True)
        
        # Link tidal constituent files
        tidal_constituents = ['M2', 'S2', 'K1', 'O1', 'N2', 'P1', 'K2', 'Q1']
        
        linked_count = 0
        for constituent in tidal_constituents:
            for var in ['elev', 'phase']:
                filename = f"tide_{constituent}_{var}.nc"
                source_file = tidal_dir / filename
                target_file = tides_target / filename
                
                if source_file.exists():
                    if target_file.exists():
                        target_file.unlink()
                    target_file.symlink_to(source_file)
                    linked_count += 1
        
        if linked_count > 0:
            print(f"      • Linked {linked_count} tidal forcing files")
    
    def _link_sst_data(self, bc_base: Path, target_dir: Path, 
                      ogcm_im: int, ogcm_jm: int) -> None:
        """
        Link SST data for coupled runs
        
        From legacy: {{ MOM6 }}setenv SSTDIR  {{ COUPLEDIR }}/SST/MERRA2/${OGCM_IM}x${OGCM_JM}/v1
        
        This is used for initialization and validation, even in coupled runs.
        """
        sst_dir = bc_base / "SST" / "MERRA2" / f"{ogcm_im}x{ogcm_jm}" / "v1"
        
        if not sst_dir.exists():
            # Not critical for coupled runs
            print(f"      ℹ SST data not found (optional for coupled): {sst_dir}")
            return
        
        # Link entire SST directory
        sst_target = target_dir / "sst_data"
        if sst_target.exists():
            sst_target.unlink()
        
        sst_target.symlink_to(sst_dir)
        print(f"      • Linked SST validation data")
    
    def _load_grid_catalog(self) -> Dict:
        """Load MOM6 grid catalog"""
        catalog_path = self.component_dir / "mom6_grid_catalog.yaml"
        with open(catalog_path, 'r') as f:
            return yaml.safe_load(f)
```

## Enhanced Grid Catalog with BC Paths

```yaml
# components/ocean/mom6/mom6_grid_catalog.yaml

grids:
  1deg:
    name: "1 degree Mercator"
    description: "Standard resolution for climate modeling"
    
    # Grid dimensions
    NX: 360
    NY: 200
    NK: 50
    IM: 360  # For BC path construction
    JM: 200
    NIGLOBAL: 360
    NJGLOBAL: 200
    NX_HALO: 4
    NY_HALO: 4
    
    # MPI layout
    layout: [18, 10]
    
    # Timestep
    DT_OCEAN: 3600
    
    # Resource estimates
    total_cores: 180
    memory_estimate_gb: 28.8
    
    # Boundary condition information
    boundary_conditions:
      base_path: "MOM6/360x200"
      grid_files:
        - grid_spec.nc
        - ocean_topog.nc
        - ocean_hgrid.nc
      initial_conditions:
        - ocean_temp_salt.res.nc
        - ocean_velocity.res.nc
        - ocean_sbc.res.nc
        - MOM.res.nc
      sst_data: "SST/MERRA2/360x200/v1"
      tides_available: true
    
    # Validation info
    tested_with:
      - atmosphere: c90
        date_tested: "2025-11-15"
        status: validated
  
  025deg:
    name: "1/4 degree tripolar"
    description: "High resolution for detailed climate studies"
    
    NX: 36
    NY: 30
    NK: 75
    IM: 1440
    JM: 1080
    NIGLOBAL: 1440
    NJGLOBAL: 1080
    NX_HALO: 4
    NY_HALO: 4
    
    layout: [36, 30]
    
    DT_OCEAN: 1800  # Smaller timestep for stability
    
    total_cores: 1080
    memory_estimate_gb: 256
    
    boundary_conditions:
      base_path: "MOM6/1440x1080"
      grid_files:
        - grid_spec.nc
        - ocean_topog.nc
        - ocean_hgrid.nc
      initial_conditions:
        - ocean_temp_salt.res.nc
        - ocean_velocity.res.nc
        - ocean_sbc.res.nc
        - MOM.res.nc
      sst_data: "SST/MERRA2/1440x1080/v1"
      tides_available: true
    
    tested_with:
      - atmosphere: c180
        date_tested: "2025-10-20"
        status: validated
```

## Alternative Implementation with More Robustness

```python
# components/ocean/mom6/config_handler.py (robust version)

import os
from pathlib import Path
from typing import Dict, Any, List, Optional
import shutil

class MOM6ConfigHandler(ComponentConfigHandler):
    
    def link_boundary_conditions(self, input_dir: Path) -> None:
        """Link MOM6 boundary conditions with error handling"""
        
        print(f"\n  Linking MOM6 boundary conditions...")
        
        # Get grid configuration
        grid_choice = self.get_config('grid.choice')
        if not grid_choice:
            raise ConfigurationError("MOM6 grid.choice is required")
        
        if grid_choice == 'custom':
            self._handle_custom_grid_bcs(input_dir)
            return
        
        # Get grid info from catalog
        catalog = self._load_grid_catalog()
        grid_info = catalog['grids'][grid_choice]
        
        # Get BC information
        bc_info = grid_info.get('boundary_conditions', {})
        if not bc_info:
            print(f"    ⚠ No BC information in catalog for {grid_choice}")
            return
        
        # Determine BC base directory
        bc_base = self._get_bc_base_path()
        bc_path = bc_info.get('base_path', f"MOM6/{grid_info['IM']}x{grid_info['JM']}")
        mom6_bc_source = bc_base / bc_path
        
        # Verify BC directory exists
        if not mom6_bc_source.exists():
            self._handle_missing_bcs(mom6_bc_source, grid_choice, grid_info)
            return
        
        # Create MOM6 input directory
        mom6_input_dir = input_dir / "INPUT"  # MOM6 convention
        mom6_input_dir.mkdir(exist_ok=True)
        
        # Link files by category
        stats = {
            'grid': self._link_grid_files(mom6_bc_source, mom6_input_dir, bc_info),
            'initial_conditions': self._link_initial_conditions(mom6_bc_source, mom6_input_dir, bc_info),
            'forcing': self._link_forcing_files(mom6_bc_source, mom6_input_dir, bc_info),
        }
        
        # Optional: tides
        if self.get_config('physics.use_tides', False):
            stats['tides'] = self._link_tidal_forcing(bc_base, mom6_input_dir)
        
        # Report
        total_linked = sum(stats.values())
        print(f"    ✓ Linked {total_linked} files:")
        for category, count in stats.items():
            if count > 0:
                print(f"      • {category}: {count} files")
    
    def _handle_custom_grid_bcs(self, input_dir: Path) -> None:
        """Handle custom grid boundary conditions"""
        print("    ⚠ Custom grid selected")
        print("      You must provide boundary condition files manually:")
        
        mom6_input_dir = input_dir / "INPUT"
        mom6_input_dir.mkdir(exist_ok=True)
        
        print(f"      Place files in: {mom6_input_dir}")
        print(f"      Required files:")
        print(f"        - grid_spec.nc")
        print(f"        - ocean_topog.nc")
        print(f"        - ocean_temp_salt.res.nc (for cold start)")
        
        # Create README
        readme = mom6_input_dir / "README_CUSTOM_GRID.txt"
        with open(readme, 'w') as f:
            f.write("Custom MOM6 Grid - Boundary Conditions Required\n")
            f.write("=" * 60 + "\n\n")
            f.write("You selected a custom grid configuration.\n")
            f.write("Please provide the following files in this directory:\n\n")
            f.write("Required:\n")
            f.write("  - grid_spec.nc (grid specification)\n")
            f.write("  - ocean_topog.nc (bathymetry/topography)\n")
            f.write("  - ocean_hgrid.nc (horizontal grid)\n\n")
            f.write("For cold start:\n")
            f.write("  - ocean_temp_salt.res.nc (initial T/S)\n")
            f.write("  - ocean_velocity.res.nc (initial U/V)\n")
            f.write("  - ocean_sbc.res.nc (surface boundary conditions)\n\n")
    
    def _handle_missing_bcs(self, expected_path: Path, 
                           grid_choice: str, grid_info: Dict) -> None:
        """Handle missing boundary conditions gracefully"""
        print(f"    ✗ Boundary conditions not found")
        print(f"      Expected: {expected_path}")
        print(f"      Grid: {grid_choice} ({grid_info['IM']}x{grid_info['JM']})")
        print()
        print(f"    Possible solutions:")
        print(f"      1. Check that BC path is correct for your site")
        print(f"      2. Set paths.boundary_conditions in your config")
        print(f"      3. Contact your system administrator")
        print(f"      4. Generate BCs using make_bcs tools")
        
        # Don't raise error - let user fix manually
        # But create a marker file
        marker = expected_path.parent / f"MISSING_BCS_{grid_choice}.txt"
        marker.parent.mkdir(parents=True, exist_ok=True)
        with open(marker, 'w') as f:
            f.write(f"Boundary conditions for {grid_choice} not found\n")
            f.write(f"Expected at: {expected_path}\n")
    
    def _link_grid_files(self, source_dir: Path, target_dir: Path,
                        bc_info: Dict) -> int:
        """Link grid files specified in BC info"""
        
        grid_files = bc_info.get('grid_files', [
            'grid_spec.nc',
            'ocean_topog.nc', 
            'ocean_hgrid.nc'
        ])
        
        linked_count = 0
        
        for filename in grid_files:
            source_file = source_dir / filename
            target_file = target_dir / filename
            
            if source_file.exists():
                if target_file.is_symlink() or target_file.exists():
                    target_file.unlink()
                target_file.symlink_to(source_file)
                linked_count += 1
            else:
                # Try INPUT subdirectory (common pattern)
                source_file_alt = source_dir / "INPUT" / filename
                if source_file_alt.exists():
                    if target_file.is_symlink() or target_file.exists():
                        target_file.unlink()
                    target_file.symlink_to(source_file_alt)
                    linked_count += 1
        
        return linked_count
    
    def _link_initial_conditions(self, source_dir: Path, target_dir: Path,
                                bc_info: Dict) -> int:
        """Link initial condition files"""
        
        # Check if cold start
        start_type = self.get_global_config('simulation.start_type', 'cold')
        if start_type != 'cold':
            return 0
        
        ic_subdir = source_dir / "INPUT"
        ic_files = bc_info.get('initial_conditions', [
            'ocean_temp_salt.res.nc',
            'ocean_velocity.res.nc',
            'ocean_sbc.res.nc',
            'MOM.res.nc',
        ])
        
        linked_count = 0
        
        for filename in ic_files:
            source_file = ic_subdir / filename
            target_file = target_dir / filename
            
            if source_file.exists():
                if target_file.is_symlink() or target_file.exists():
                    target_file.unlink()
                target_file.symlink_to(source_file)
                linked_count += 1
        
        return linked_count
    
    def _link_forcing_files(self, source_dir: Path, target_dir: Path,
                           bc_info: Dict) -> int:
        """
        Link forcing files for MOM6
        
        For coupled runs, these are often optional (forcing from atmosphere)
        For uncoupled runs, need wind stress, heat flux, etc.
        """
        # Check if this is a coupled run
        is_coupled = self._is_coupled_run()
        
        if is_coupled:
            # Coupled - forcing comes from atmosphere via coupler
            return 0
        
        # Uncoupled - need forcing files
        forcing_dir = source_dir / "FORCING"
        if not forcing_dir.exists():
            print(f"    ⚠ Forcing directory not found (needed for uncoupled): {forcing_dir}")
            return 0
        
        forcing_files = [
            'taux.nc',
            'tauy.nc',
            'q_flux.nc',
            'swflx.nc',
            'lw_flux.nc',
            'precip.nc',
            'runoff.nc',
        ]
        
        linked_count = 0
        for filename in forcing_files:
            source_file = forcing_dir / filename
            target_file = target_dir / filename
            
            if source_file.exists():
                if target_file.is_symlink() or target_file.exists():
                    target_file.unlink()
                target_file.symlink_to(source_file)
                linked_count += 1
        
        return linked_count
    
    def _link_tidal_forcing(self, bc_base: Path, target_dir: Path) -> int:
        """Link tidal forcing data"""
        
        tidal_dir = bc_base / "tides"
        if not tidal_dir.exists():
            print(f"    ⚠ Tidal forcing not found: {tidal_dir}")
            return 0
        
        # Link entire tides directory
        tides_target = target_dir / "tides"
        if tides_target.is_symlink() or tides_target.exists():
            if tides_target.is_symlink():
                tides_target.unlink()
            else:
                shutil.rmtree(tides_target)
        
        tides_target.symlink_to(tidal_dir)
        
        # Count files
        tidal_file_count = len(list(tidal_dir.glob("*.nc")))
        return tidal_file_count
    
    def _is_coupled_run(self) -> bool:
        """Check if this is a coupled atmosphere-ocean run"""
        components = self.get_global_config('components', {})
        atmosphere = components.get('atmosphere')
        return atmosphere is not None and atmosphere != 'none'
    
    def _get_bc_base_path(self) -> Path:
        """Get boundary condition base path"""
        # Try user config first
        bc_base = self.get_global_config('paths.boundary_conditions')
        if bc_base:
            return Path(bc_base)
        
        # Site-specific defaults
        site = self.get_global_config('system.site', 'NCCS')
        
        site_paths = {
            'NCCS': Path('/discover/nobackup/projects/gmao/ssd/aogcm/ocean_bcs'),
            'NAS': Path('/nobackup/gmao_SIteam/ModelData/bcs_shared/make_bcs_inputs/ocean'),
        }
        
        return site_paths.get(site, site_paths['NCCS'])
```

## Testing the BC Linking

```python
# tests/test_mom6_bc_linking.py

import pytest
from pathlib import Path
import tempfile
import yaml

def test_mom6_bc_linking_1deg():
    """Test BC linking for 1 degree grid"""
    
    # Setup test config
    config = {
        'components': {'ocean': 'mom6', 'atmosphere': 'geos_agcm'},
        'geos_agcm': {'resolution': 'c90'},
        'mom6': {
            'grid': {'choice': '1deg'},
            'physics': {'use_tides': False}
        },
        'paths': {
            'boundary_conditions': '/path/to/test/bcs'
        },
        'simulation': {'start_type': 'cold'}
    }
    
    # Create handler
    handler = MOM6ConfigHandler('mom6', config, Path('/model/root'))
    
    # Create temp input directory
    with tempfile.TemporaryDirectory() as tmpdir:
        input_dir = Path(tmpdir) / "input"
        input_dir.mkdir()
        
        # Link BCs
        handler.link_boundary_conditions(input_dir)
        
        # Verify expected structure
        assert (input_dir / "INPUT").exists()
        assert (input_dir / "INPUT" / "grid_spec.nc").is_symlink()
        assert (input_dir / "INPUT" / "ocean_topog.nc").is_symlink()
```

## Example Output During Experiment Setup

```bash
$ python make_experiment.py my_climate_run.yaml

...

Step 6: Linking boundary conditions...

  Component: geos_agcm
    ✓ Linked atmosphere boundary conditions
      Source: /discover/nobackup/projects/gmao/esm/boundary_conditions/NL3/C96
      • Linked 15 tile files
      • Linked 8 topography files
      • Linked 22 vegetation files

  Linking MOM6 boundary conditions...
    ✓ Linked 18 files:
      • grid: 3 files
      • initial_conditions: 4 files
      • forcing: 0 files (coupled run)
      Source: /discover/nobackup/projects/gmao/ssd/aogcm/ocean_bcs/MOM6/360x200
      Target: /discover/nobackup/username/experiments/my_exp/input/INPUT

  Component: cice6
    ✓ Linked CICE6 boundary conditions
      Source: /discover/nobackup/projects/gmao/ssd/aogcm/cice_bcs/360x200
      • Linked 3 grid files
      • Linked 1 initial condition file

...
```

Does this implementation match what you need? The key aspects are:

1. **Uses grid catalog** to find BC paths
2. **Handles missing files gracefully** with helpful error messages
3. **Distinguishes required vs optional** files
4. **Site-aware** (different paths for NCCS vs NAS)
5. **Conditional linking** (tides only if enabled, ICs only for cold start)
6. **Clear reporting** of what was linked


**User**
Is there a procedure that invokes link_boundary_conditions() across the set of components?


**ChatGSFC**
Yes! That's one of the modular setup steps. Let me show you:

## Setup Step: Link Boundary Conditions

```python
# setup_steps/link_bcs.py
"""
Boundary condition linking across all components

This module coordinates BC linking for all active components
"""

from pathlib import Path
from typing import Dict, Any
import subprocess

def link_all_boundary_conditions(exp_dir: Path, 
                                 config: Dict[str, Any],
                                 component_handlers: Dict) -> None:
    """
    Link boundary conditions for all active components
    
    This is Step 6 in the experiment setup workflow.
    
    Coordinates:
    1. Global/shared boundary conditions (via linkbcs script)
    2. Component-specific boundary conditions (via handlers)
    
    Args:
        exp_dir: Experiment directory
        config: Full experiment configuration
        component_handlers: Dict of component_id -> handler instances
    """
    print("\nStep 6: Linking boundary conditions...")
    
    input_dir = exp_dir / "input"
    input_dir.mkdir(exist_ok=True)
    
    # Step 6a: Generate and run linkbcs script (for GEOS-specific shared BCs)
    # This handles land surface, chemistry, aerosols, etc.
    _generate_and_run_linkbcs(exp_dir, config)
    
    # Step 6b: Call each component's BC linking method
    for comp_id, handler in component_handlers.items():
        try:
            print(f"\n  Component: {comp_id}")
            handler.link_boundary_conditions(input_dir)
        except Exception as e:
            print(f"    ✗ Error linking BCs for {comp_id}: {e}")
            # Continue with other components
    
    print("\n  ✓ Boundary condition linking complete")


def _generate_and_run_linkbcs(exp_dir: Path, config: Dict[str, Any]) -> None:
    """
    Generate and execute linkbcs script
    
    Legacy: linkbcs.tmpl → linkbcs (via sed)
    Modern: Generate from template with proper substitution
    
    This script handles GEOS-specific shared boundary conditions:
    - Land surface tiles (resolution and LSM-version specific)
    - Chemistry/aerosol data
    - Vegetation/albedo data
    - Topography files
    """
    print("\n  Generating linkbcs script...")
    
    # Generate the linkbcs script
    from setup_steps.create_auxiliary import generate_linkbcs_script
    linkbcs_path = generate_linkbcs_script(exp_dir, config)
    
    # Make it executable
    linkbcs_path.chmod(0o755)
    
    print(f"    ✓ Generated: {linkbcs_path}")
    
    # Execute linkbcs
    print(f"  Executing linkbcs...")
    
    # Get start year for date-dependent BCs
    start_year = config.get('simulation', {}).get('start_year', 2000)
    
    try:
        result = subprocess.run(
            [str(linkbcs_path)],
            cwd=exp_dir,
            env={
                **os.environ,
                'YEAR': str(start_year),
            },
            check=True,
            capture_output=True,
            text=True
        )
        
        # Parse output to show what was linked
        if result.stdout:
            for line in result.stdout.split('\n'):
                if line.strip():
                    print(f"    {line}")
        
        print(f"    ✓ linkbcs completed successfully")
        
    except subprocess.CalledProcessError as e:
        print(f"    ✗ linkbcs failed:")
        print(f"      {e.stderr}")
        raise
```

## Called from make_experiment.py

```python
# make_experiment.py (orchestrator)

class ExperimentBuilder:
    """Orchestrates experiment setup"""
    
    def build(self, verbose: bool = False):
        """Execute full experiment setup"""
        
        print("=" * 70)
        print(f"Building Experiment: {self.exp_name}")
        print("=" * 70)
        
        # Step 1: Validation
        if not self.validate_all_components():
            print("\nERROR: Configuration validation failed")
            sys.exit(1)
        
        # Step 2: Create structure
        self.create_experiment_directory()
        
        # Step 3: Copy RC files
        self.copy_installation_rc_files()
        
        # Step 4: Generate component configs
        self.generate_component_configs()
        
        # Step 5: Process HISTORY
        self.process_history_template()
        
        # Step 6: Link boundary conditions (calls component handlers)
        self.link_boundary_conditions()
        
        # Step 7: Calculate resources
        resources = self.calculate_resources()
        
        # Step 8: Generate batch scripts
        self.create_run_script(resources)
        
        # Step 9: Auxiliary scripts
        self.run_post_setup_hooks()
        
        # Step 10: Save metadata
        self.save_metadata(resources)
        
        print("\n" + "=" * 70)
        print("✓ Experiment setup complete!")
        print("=" * 70)
    
    def link_boundary_conditions(self):
        """
        Step 6: Link boundary conditions
        
        Delegates to setup_steps.link_bcs module which:
        1. Generates and runs linkbcs script (shared GEOS BCs)
        2. Calls each component handler's link_boundary_conditions()
        """
        from setup_steps import link_bcs
        
        link_bcs.link_all_boundary_conditions(
            self.exp_dir,
            self.config,
            self.handlers
        )
```

## Complete Flow

```
make_experiment.py (orchestrator)
        ↓
    Step 6: self.link_boundary_conditions()
        ↓
    setup_steps/link_bcs.py :: link_all_boundary_conditions()
        ↓
        ├─→ _generate_and_run_linkbcs()
        │   └─→ Links shared GEOS BCs (land, chem, etc.)
        │
        └─→ for each component:
            ├─→ mom6_handler.link_boundary_conditions(input_dir)
            │   └─→ Links MOM6-specific BCs (grid, ICs, tides)
            │
            ├─→ cice6_handler.link_boundary_conditions(input_dir)
            │   └─→ Links CICE6-specific BCs (grid, ICs)
            │
            └─→ geos_handler.link_boundary_conditions(input_dir)
                └─→ Links any GEOS-specific files (if needed)
```

## Alternative: Parallel BC Linking

If BC linking is slow, you could parallelize:

```python
# setup_steps/link_bcs.py (parallel version)

from concurrent.futures import ThreadPoolExecutor, as_completed

def link_all_boundary_conditions(exp_dir: Path, 
                                 config: Dict[str, Any],
                                 component_handlers: Dict) -> None:
    """Link BCs in parallel for speed"""
    
    print("\nStep 6: Linking boundary conditions...")
    
    input_dir = exp_dir / "input"
    input_dir.mkdir(exist_ok=True)
    
    # Generate linkbcs script first (sequential - it's fast)
    _generate_and_run_linkbcs(exp_dir, config)
    
    # Link component BCs in parallel
    print("\n  Linking component boundary conditions (parallel)...")
    
    with ThreadPoolExecutor(max_workers=len(component_handlers)) as executor:
        # Submit all component BC linking tasks
        futures = {
            executor.submit(handler.link_boundary_conditions, input_dir): comp_id
            for comp_id, handler in component_handlers.items()
        }
        
        # Collect results
        for future in as_completed(futures):
            comp_id = futures[future]
            try:
                future.result()
                print(f"    ✓ {comp_id} BCs linked")
            except Exception as e:
                print(f"    ✗ {comp_id} BC linking failed: {e}")
    
    print("\n  ✓ Boundary condition linking complete")
```

## Summary

Yes, there's a dedicated procedure `link_all_boundary_conditions()` in `setup_steps/link_bcs.py` that:

1. **Is called by** `make_experiment.py` as Step 6
2. **Generates** the linkbcs script for shared BCs
3. **Iterates** over all component handlers
4. **Calls** each handler's `link_boundary_conditions()` method
5. **Reports** progress and errors

This keeps the orchestrator (`make_experiment.py`) clean and component-agnostic while coordinating the BC linking across all components.


**User**
Instead of print statements would it make sense to use python logging?


**ChatGSFC**
Absolutely! Using Python's `logging` module is much better practice. Here's how to implement it:

## Logging Strategy

```python
# logging_config.py
"""
Centralized logging configuration for ESM scripting system
"""

import logging
import sys
from pathlib import Path
from datetime import datetime

def setup_logging(log_level: str = "INFO",
                 log_file: Path = None,
                 verbose: bool = False) -> logging.Logger:
    """
    Setup logging for ESM scripts
    
    Args:
        log_level: DEBUG, INFO, WARNING, ERROR
        log_file: Optional file to write logs to
        verbose: If True, use DEBUG level
    
    Returns:
        Configured root logger
    """
    if verbose:
        log_level = "DEBUG"
    
    # Create logger
    logger = logging.getLogger('esm_scripting')
    logger.setLevel(getattr(logging, log_level.upper()))
    
    # Create formatters
    detailed_formatter = logging.Formatter(
        '%(asctime)s - %(name)s - %(levelname)s - %(message)s',
        datefmt='%Y-%m-%d %H:%M:%S'
    )
    
    simple_formatter = logging.Formatter(
        '%(levelname)s: %(message)s'
    )
    
    # Console handler (user-friendly)
    console_handler = logging.StreamHandler(sys.stdout)
    console_handler.setLevel(logging.INFO)
    console_handler.setFormatter(simple_formatter)
    logger.addHandler(console_handler)
    
    # File handler (detailed) - optional
    if log_file:
        file_handler = logging.FileHandler(log_file)
        file_handler.setLevel(logging.DEBUG)
        file_handler.setFormatter(detailed_formatter)
        logger.addHandler(file_handler)
    
    return logger


def get_logger(name: str = None) -> logging.Logger:
    """Get a logger instance for a module"""
    if name:
        return logging.getLogger(f'esm_scripting.{name}')
    return logging.getLogger('esm_scripting')
```

## Updated Component Handler with Logging

```python
# components/ocean/mom6/config_handler.py (with logging)

import logging
from pathlib import Path
from typing import Dict, Any, List

from component_interface import ComponentConfigHandler

logger = logging.getLogger('esm_scripting.mom6')

class MOM6ConfigHandler(ComponentConfigHandler):
    """MOM6 configuration handler with proper logging"""
    
    def link_boundary_conditions(self, input_dir: Path) -> None:
        """Link MOM6 boundary conditions"""
        
        logger.info("Linking MOM6 boundary conditions...")
        
        # Get grid configuration
        grid_choice = self.get_config('grid.choice')
        if not grid_choice:
            logger.error("MOM6 grid.choice is required")
            raise ConfigurationError("MOM6 grid.choice is required")
        
        if grid_choice == 'custom':
            logger.warning("Custom grid - BC linking skipped")
            self._handle_custom_grid_bcs(input_dir)
            return
        
        # Get grid info from catalog
        logger.debug(f"Loading grid catalog for choice: {grid_choice}")
        catalog = self._load_grid_catalog()
        grid_info = catalog['grids'][grid_choice]
        
        # Get BC paths
        bc_base = self._get_bc_base_path()
        bc_path = grid_info.get('boundary_conditions', {}).get('base_path')
        mom6_bc_source = bc_base / bc_path
        
        logger.debug(f"BC source directory: {mom6_bc_source}")
        
        # Verify BC directory exists
        if not mom6_bc_source.exists():
            logger.error(f"BC directory not found: {mom6_bc_source}")
            self._handle_missing_bcs(mom6_bc_source, grid_choice, grid_info)
            return
        
        # Create MOM6 input directory
        mom6_input_dir = input_dir / "INPUT"
        mom6_input_dir.mkdir(exist_ok=True)
        logger.debug(f"Created input directory: {mom6_input_dir}")
        
        # Link files by category
        stats = {}
        
        try:
            stats['grid'] = self._link_grid_files(
                mom6_bc_source, mom6_input_dir, 
                grid_info.get('boundary_conditions', {})
            )
            logger.debug(f"Linked {stats['grid']} grid files")
            
            stats['initial_conditions'] = self._link_initial_conditions(
                mom6_bc_source, mom6_input_dir,
                grid_info.get('boundary_conditions', {})
            )
            logger.debug(f"Linked {stats['initial_conditions']} initial condition files")
            
            # Optional: tides
            if self.get_config('physics.use_tides', False):
                logger.info("Tides enabled - linking tidal forcing")
                stats['tides'] = self._link_tidal_forcing(bc_base, mom6_input_dir)
                logger.debug(f"Linked {stats['tides']} tidal files")
        
        except Exception as e:
            logger.error(f"Error during BC linking: {e}", exc_info=True)
            raise
        
        # Success report
        total_linked = sum(stats.values())
        logger.info(f"✓ Linked {total_linked} MOM6 files")
        
        for category, count in stats.items():
            if count > 0:
                logger.info(f"  • {category}: {count} files")
        
        logger.info(f"  Source: {mom6_bc_source}")
        logger.info(f"  Target: {mom6_input_dir}")
    
    def _link_grid_files(self, source_dir: Path, target_dir: Path,
                        bc_info: Dict) -> int:
        """Link grid files"""
        
        logger.debug(f"Linking grid files from {source_dir}")
        
        grid_files = bc_info.get('grid_files', [
            'grid_spec.nc',
            'ocean_topog.nc', 
            'ocean_hgrid.nc'
        ])
        
        linked_count = 0
        
        for filename in grid_files:
            source_file = source_dir / filename
            target_file = target_dir / filename
            
            if source_file.exists():
                if target_file.is_symlink() or target_file.exists():
                    target_file.unlink()
                target_file.symlink_to(source_file)
                linked_count += 1
                logger.debug(f"  Linked: {filename}")
            else:
                # Try INPUT subdirectory
                source_file_alt = source_dir / "INPUT" / filename
                if source_file_alt.exists():
                    if target_file.is_symlink() or target_file.exists():
                        target_file.unlink()
                    target_file.symlink_to(source_file_alt)
                    linked_count += 1
                    logger.debug(f"  Linked: {filename} (from INPUT/)")
                else:
                    logger.warning(f"  Grid file not found: {filename}")
        
        return linked_count
    
    def _handle_missing_bcs(self, expected_path: Path, 
                           grid_choice: str, grid_info: Dict) -> None:
        """Handle missing boundary conditions"""
        
        logger.error("Boundary conditions not found")
        logger.error(f"  Expected: {expected_path}")
        logger.error(f"  Grid: {grid_choice} ({grid_info['IM']}x{grid_info['JM']})")
        logger.info("")
        logger.info("Possible solutions:")
        logger.info("  1. Check that BC path is correct for your site")
        logger.info("  2. Set paths.boundary_conditions in your config")
        logger.info("  3. Contact your system administrator")
        logger.info("  4. Generate BCs using make_bcs tools")
        
        # Create marker file
        marker = expected_path.parent / f"MISSING_BCS_{grid_choice}.txt"
        marker.parent.mkdir(parents=True, exist_ok=True)
        with open(marker, 'w') as f:
            f.write(f"Boundary conditions for {grid_choice} not found\n")
            f.write(f"Expected at: {expected_path}\n")
        
        logger.debug(f"Created marker file: {marker}")
```

## Updated setup_steps/link_bcs.py

```python
# setup_steps/link_bcs.py (with logging)

import logging
from pathlib import Path
from typing import Dict, Any
import subprocess
import os

logger = logging.getLogger('esm_scripting.link_bcs')

def link_all_boundary_conditions(exp_dir: Path, 
                                 config: Dict[str, Any],
                                 component_handlers: Dict) -> None:
    """Link boundary conditions for all active components"""
    
    logger.info("=" * 70)
    logger.info("Step 6: Linking Boundary Conditions")
    logger.info("=" * 70)
    
    input_dir = exp_dir / "input"
    input_dir.mkdir(exist_ok=True)
    logger.debug(f"Input directory: {input_dir}")
    
    # Generate and run linkbcs script
    try:
        _generate_and_run_linkbcs(exp_dir, config)
    except Exception as e:
        logger.error(f"linkbcs script failed: {e}")
        logger.warning("Continuing with component-specific BC linking...")
    
    # Link component BCs
    success_count = 0
    failure_count = 0
    
    for comp_id, handler in component_handlers.items():
        try:
            logger.info(f"Component: {comp_id}")
            handler.link_boundary_conditions(input_dir)
            success_count += 1
        except Exception as e:
            logger.error(f"Error linking BCs for {comp_id}: {e}", exc_info=True)
            failure_count += 1
    
    # Summary
    logger.info("")
    logger.info(f"BC linking summary: {success_count} succeeded, {failure_count} failed")
    
    if failure_count > 0:
        logger.warning("Some boundary conditions could not be linked")
        logger.warning("Check logs above for details")
    else:
        logger.info("✓ All boundary conditions linked successfully")


def _generate_and_run_linkbcs(exp_dir: Path, config: Dict[str, Any]) -> None:
    """Generate and execute linkbcs script"""
    
    logger.info("Generating linkbcs script for shared boundary conditions...")
    
    # Generate the script
    from setup_steps.create_auxiliary import generate_linkbcs_script
    linkbcs_path = generate_linkbcs_script(exp_dir, config)
    linkbcs_path.chmod(0o755)
    
    logger.debug(f"linkbcs script: {linkbcs_path}")
    
    # Execute it
    logger.info("Executing linkbcs script...")
    
    start_year = config.get('simulation', {}).get('start_year', 2000)
    logger.debug(f"Using start year: {start_year}")
    
    try:
        result = subprocess.run(
            [str(linkbcs_path)],
            cwd=exp_dir,
            env={**os.environ, 'YEAR': str(start_year)},
            check=True,
            capture_output=True,
            text=True
        )
        
        # Log output
        if result.stdout:
            for line in result.stdout.strip().split('\n'):
                if line:
                    logger.debug(f"  linkbcs: {line}")
        
        logger.info("✓ linkbcs completed successfully")
        
    except subprocess.CalledProcessError as e:
        logger.error("linkbcs script failed")
        if e.stderr:
            for line in e.stderr.strip().split('\n'):
                logger.error(f"  {line}")
        raise
```

## Updated make_experiment.py

```python
#!/usr/bin/env python3
# make_experiment.py (with logging)

import logging
import argparse
from pathlib import Path
import sys

from logging_config import setup_logging, get_logger
from component_manager import ComponentManager

logger = get_logger('make_experiment')

class ExperimentBuilder:
    """Orchestrates experiment setup"""
    
    def __init__(self, config_file: str, 
                 registry_file: str = "registry.yaml",
                 model_root: Path = None):
        
        logger.info(f"Initializing experiment builder")
        logger.debug(f"Config file: {config_file}")
        logger.debug(f"Registry: {registry_file}")
        
        # Load configuration
        with open(config_file, 'r') as f:
            self.config = yaml.safe_load(f)
        
        self.exp_name = self.config.get('experiment', {}).get('name')
        logger.info(f"Experiment: {self.exp_name}")
        
        # Initialize component manager
        self.component_mgr = ComponentManager(
            str(model_root / registry_file),
            model_root
        )
        
        # Determine active components
        self.active_components = self.component_mgr.get_active_components(self.config)
        logger.info(f"Active components: {', '.join(self.active_components)}")
        
        # Load handlers
        self.handlers = {}
        for comp_id in self.active_components:
            handler = self.component_mgr.load_component_handler(comp_id, self.config)
            self.handlers[comp_id] = handler
            logger.debug(f"Loaded handler for {comp_id}")
        
        # Setup paths
        exp_root = Path(self.config.get('experiment_root', './experiments'))
        self.exp_dir = exp_root / self.exp_name
    
    def build(self, verbose: bool = False):
        """Execute full experiment setup"""
        
        logger.info("=" * 70)
        logger.info(f"Building Experiment: {self.exp_name}")
        logger.info("=" * 70)
        
        try:
            # Step 1: Validation
            logger.info("\nStep 1: Validating configuration...")
            if not self.validate_all_components():
                logger.error("Configuration validation failed")
                sys.exit(1)
            
            # Step 2: Create structure
            logger.info("\nStep 2: Creating directory structure...")
            self.create_experiment_directory()
            
            # Step 3: Copy RC files
            logger.info("\nStep 3: Copying installation RC files...")
            self.copy_installation_rc_files()
            
            # Step 4: Generate component configs
            logger.info("\nStep 4: Generating component configurations...")
            self.generate_component_configs()
            
            # Step 5: Process HISTORY
            logger.info("\nStep 5: Processing HISTORY template...")
            self.process_history_template()
            
            # Step 6: Link boundary conditions
            logger.info("\nStep 6: Linking boundary conditions...")
            self.link_boundary_conditions()
            
            # Step 7: Calculate resources
            logger.info("\nStep 7: Calculating resource requirements...")
            resources = self.calculate_resources()
            
            # Step 8: Generate batch scripts
            logger.info("\nStep 8: Generating batch scripts...")
            self.create_run_script(resources)
            
            # Step 9: Post-setup hooks
            logger.info("\nStep 9: Running post-setup hooks...")
            self.run_post_setup_hooks()
            
            # Step 10: Save metadata
            logger.info("\nStep 10: Saving experiment metadata...")
            self.save_metadata(resources)
            
            logger.info("\n" + "=" * 70)
            logger.info("✓ Experiment setup complete!")
            logger.info(f"  Directory: {self.exp_dir}")
            logger.info(f"  Submit: cd {self.exp_dir}/scripts && sbatch run_model.sh")
            logger.info("=" * 70)
            
        except Exception as e:
            logger.error(f"Experiment setup failed: {e}", exc_info=True)
            logger.error("Check the log for details")
            sys.exit(1)
    
    def validate_all_components(self) -> bool:
        """Validate all component configurations"""
        
        all_valid = True
        
        for comp_id, handler in self.handlers.items():
            logger.debug(f"Validating {comp_id}...")
            errors = handler.validate_configuration()
            
            if errors:
                logger.error(f"✗ {comp_id}: INVALID")
                for error in errors:
                    logger.error(f"    - {error}")
                all_valid = False
            else:
                logger.info(f"  ✓ {comp_id}: valid")
        
        return all_valid
    
    def link_boundary_conditions(self):
        """Step 6: Link boundary conditions"""
        from setup_steps import link_bcs
        
        link_bcs.link_all_boundary_conditions(
            self.exp_dir,
            self.config,
            self.handlers
        )
    
    def calculate_resources(self) -> Dict[str, Any]:
        """Calculate total resource requirements"""
        
        total_resources = {
            'cores': 0,
            'total_memory_gb': 0,
            'components': {}
        }
        
        for comp_id, handler in self.handlers.items():
            logger.debug(f"Calculating resources for {comp_id}...")
            
            comp_resources = handler.get_resource_requirements()
            
            logger.info(f"\n  Component: {comp_id}")
            logger.info(f"    Cores: {comp_resources['cores']}")
            logger.info(f"    Memory: {comp_resources.get('total_memory_gb', 0):.1f} GB")
            
            total_resources['cores'] += comp_resources['cores']
            total_resources['total_memory_gb'] += comp_resources.get('total_memory_gb', 0)
            total_resources['components'][comp_id] = comp_resources
        
        # Add coupling overhead
        coupling_overhead = int(total_resources['cores'] * 0.05)
        total_resources['cores'] += coupling_overhead
        total_resources['coupling_overhead'] = coupling_overhead
        
        logger.debug(f"Added coupling overhead: {coupling_overhead} cores")
        
        # Round to node boundaries
        cores_per_node = self.config.get('system', {}).get('cores_per_node', 48)
        nodes_required = (total_resources['cores'] + cores_per_node - 1) // cores_per_node
        total_resources['nodes_required'] = nodes_required
        total_resources['total_cores_allocated'] = nodes_required * cores_per_node
        
        logger.info(f"\n  Total:")
        logger.info(f"    Cores: {total_resources['total_cores_allocated']} "
                   f"({nodes_required} nodes @ {cores_per_node} cores/node)")
        logger.info(f"    Memory: {total_resources['total_memory_gb']:.1f} GB")
        
        return total_resources


def main():
    parser = argparse.ArgumentParser(
        description='Create experiment from configuration')
    parser.add_argument('config', help='Experiment configuration YAML')
    parser.add_argument('--registry', default='registry.yaml',
                       help='Component registry file')
    parser.add_argument('--model-root', type=Path,
                       help='Model installation directory')
    parser.add_argument('--verbose', '-v', action='store_true',
                       help='Verbose output (DEBUG level)')
    parser.add_argument('--log-file', type=Path,
                       help='Write detailed log to file')
    parser.add_argument('--log-level', default='INFO',
                       choices=['DEBUG', 'INFO', 'WARNING', 'ERROR'],
                       help='Logging level')
    
    args = parser.parse_args()
    
    # Setup logging
    log_file = args.log_file
    if not log_file and args.verbose:
        # Auto-generate log file in verbose mode
        from datetime import datetime
        timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
        log_file = Path(f"make_experiment_{timestamp}.log")
    
    setup_logging(
        log_level=args.log_level,
        log_file=log_file,
        verbose=args.verbose
    )
    
    logger.info("ESM Experiment Builder")
    logger.info(f"Config: {args.config}")
    
    if log_file:
        logger.info(f"Detailed log: {log_file}")
    
    # Build experiment
    builder = ExperimentBuilder(
        args.config,
        registry_file=args.registry,
        model_root=args.model_root
    )
    
    builder.build(verbose=args.verbose)


if __name__ == '__main__':
    main()
```

## Logging Levels Guide

```python
# When to use each logging level:

# DEBUG - Detailed information for diagnosing problems
logger.debug(f"Loading grid catalog from {catalog_path}")
logger.debug(f"BC source directory: {mom6_bc_source}")
logger.debug(f"Linked: {filename}")

# INFO - Confirmation that things are working as expected
logger.info("Linking MOM6 boundary conditions...")
logger.info(f"✓ Linked {total_linked} MOM6 files")
logger.info(f"  Component: {comp_id}")

# WARNING - Something unexpected but not critical
logger.warning("Custom grid - BC linking skipped")
logger.warning(f"Grid file not found: {filename}")
logger.warning("Some boundary conditions could not be linked")

# ERROR - Serious problem, function cannot complete
logger.error("BC directory not found: {mom6_bc_source}")
logger.error(f"Configuration validation failed")
logger.error(f"Error linking BCs for {comp_id}: {e}", exc_info=True)
```

## Example Output

### Normal Run (INFO level)
```bash
$ python make_experiment.py my_config.yaml

INFO: ESM Experiment Builder
INFO: Config: my_config.yaml
INFO: Initializing experiment builder
INFO: Experiment: coupled_historical_test_001
INFO: Active components: geos_agcm, mom6, cice6

======================================================================
Step 6: Linking Boundary Conditions
======================================================================

INFO: Generating linkbcs script for shared boundary conditions...
INFO: ✓ linkbcs completed successfully
INFO: Component: geos_agcm
INFO: ✓ Linked atmosphere boundary conditions
INFO: Component: mom6
INFO: Linking MOM6 boundary conditions...
INFO: ✓ Linked 18 MOM6 files
INFO:   • grid: 3 files
INFO:   • initial_conditions: 4 files
INFO:   Source: /discover/nobackup/.../MOM6/360x200
INFO:   Target: /discover/.../input/INPUT
INFO: Component: cice6
INFO: ✓ Linked CICE6 boundary conditions

INFO: BC linking summary: 3 succeeded, 0 failed
INFO: ✓ All boundary conditions linked successfully
```

### Verbose Run (DEBUG level)
```bash
$ python make_experiment.py my_config.yaml --verbose

DEBUG: Config file: my_config.yaml
DEBUG: Registry: registry.yaml
INFO: Experiment: coupled_historical_test_001
DEBUG: Loaded handler for geos_agcm
DEBUG: Loaded handler for mom6
DEBUG: Loaded handler for cice6

INFO: Step 6: Linking boundary conditions...
DEBUG: Input directory: /discover/.../experiments/my_exp/input
DEBUG: Loading grid catalog for choice: 1deg
DEBUG: BC source directory: /discover/.../ocean_bcs/MOM6/360x200
DEBUG: Created input directory: /discover/.../input/INPUT
DEBUG: Linking grid files from /discover/.../ocean_bcs/MOM6/360x200
DEBUG:   Linked: grid_spec.nc
DEBUG:   Linked: ocean_topog.nc
DEBUG:   Linked: ocean_hgrid.nc
DEBUG: Linked 3 grid files
DEBUG: Linking initial conditions...
DEBUG:   Linked: ocean_temp_salt.res.nc
DEBUG: Linked 4 initial condition files
INFO: ✓ Linked 18 MOM6 files
...
```

### Error Case
```bash
$ python make_experiment.py my_config.yaml

INFO: Component: mom6
INFO: Linking MOM6 boundary conditions...
ERROR: Boundary conditions not found
ERROR:   Expected: /discover/.../MOM6/360x200
ERROR:   Grid: 1deg (360x200)
INFO: 
INFO: Possible solutions:
INFO:   1. Check that BC path is correct for your site
INFO:   2. Set paths.boundary_conditions in your config
INFO:   3. Contact your system administrator
INFO:   4. Generate BCs using make_bcs tools
ERROR: Error linking BCs for mom6: BC directory not found
```

## Benefits of Using Logging

✅ **Configurable verbosity** - Users choose detail level  
✅ **File logging** - Detailed logs saved automatically  
✅ **Structured output** - Clear levels (INFO, WARNING, ERROR)  
✅ **Debug support** - `exc_info=True` for stack traces  
✅ **Performance** - Debug statements only evaluated if needed  
✅ **Professional** - Standard Python practice  
✅ **Parseable** - Logs can be analyzed programmatically  
✅ **Context** - Module names show where messages come from  

This is much better than print statements!


**User**
it looks like the updated link_bcs.py was truncated


**ChatGSFC**
You're right! Let me provide the complete `setup_steps/link_bcs.py`:

```python
# setup_steps/link_bcs.py
"""
Boundary condition linking across all components

This module coordinates BC linking for all active components.
Part of the modular experiment setup workflow (Step 6).
"""

import logging
from pathlib import Path
from typing import Dict, Any
import subprocess
import os

logger = logging.getLogger('esm_scripting.link_bcs')


def link_all_boundary_conditions(exp_dir: Path, 
                                 config: Dict[str, Any],
                                 component_handlers: Dict) -> None:
    """
    Link boundary conditions for all active components
    
    This is Step 6 in the experiment setup workflow.
    
    Coordinates:
    1. Global/shared boundary conditions (via linkbcs script)
    2. Component-specific boundary conditions (via handlers)
    
    Args:
        exp_dir: Experiment directory
        config: Full experiment configuration
        component_handlers: Dict of component_id -> handler instances
    """
    logger.info("=" * 70)
    logger.info("Step 6: Linking Boundary Conditions")
    logger.info("=" * 70)
    
    input_dir = exp_dir / "input"
    input_dir.mkdir(exist_ok=True)
    logger.debug(f"Input directory: {input_dir}")
    
    # Step 6a: Generate and run linkbcs script (for GEOS-specific shared BCs)
    # This handles land surface, chemistry, aerosols, etc.
    try:
        _generate_and_run_linkbcs(exp_dir, config)
    except Exception as e:
        logger.error(f"linkbcs script failed: {e}")
        logger.warning("Continuing with component-specific BC linking...")
        # Don't fail - component BCs might still work
    
    # Step 6b: Call each component's BC linking method
    success_count = 0
    failure_count = 0
    
    for comp_id, handler in component_handlers.items():
        try:
            logger.info(f"\nComponent: {comp_id}")
            handler.link_boundary_conditions(input_dir)
            success_count += 1
        except Exception as e:
            logger.error(f"Error linking BCs for {comp_id}: {e}", exc_info=True)
            failure_count += 1
            # Continue with other components
    
    # Summary
    logger.info("")
    logger.info(f"BC linking summary: {success_count} succeeded, {failure_count} failed")
    
    if failure_count > 0:
        logger.warning("Some boundary conditions could not be linked")
        logger.warning("Check logs above for details")
        logger.warning("Experiment may not be complete")
    else:
        logger.info("✓ All boundary conditions linked successfully")


def _generate_and_run_linkbcs(exp_dir: Path, config: Dict[str, Any]) -> None:
    """
    Generate and execute linkbcs script
    
    Legacy: linkbcs.tmpl → linkbcs (via sed)
    Modern: Generate from template with proper substitution
    
    This script handles GEOS-specific shared boundary conditions:
    - Land surface tiles (resolution and LSM-version specific)
    - Chemistry/aerosol data
    - Vegetation/albedo data
    - Topography files
    
    Args:
        exp_dir: Experiment directory
        config: Full experiment configuration
    """
    logger.info("Generating linkbcs script for shared boundary conditions...")
    
    # Generate the linkbcs script
    from setup_steps.create_auxiliary import generate_linkbcs_script
    linkbcs_path = generate_linkbcs_script(exp_dir, config)
    
    # Make it executable
    linkbcs_path.chmod(0o755)
    logger.debug(f"linkbcs script: {linkbcs_path}")
    
    # Execute linkbcs
    logger.info("Executing linkbcs script...")
    
    # Get start year for date-dependent BCs
    start_year = config.get('simulation', {}).get('start_year', 2000)
    logger.debug(f"Using start year: {start_year}")
    
    # Setup environment for linkbcs
    env = os.environ.copy()
    env['YEAR'] = str(start_year)
    
    # Additional environment variables linkbcs might need
    if 'paths' in config:
        if 'boundary_conditions' in config['paths']:
            env['BCSDIR'] = str(config['paths']['boundary_conditions'])
    
    try:
        result = subprocess.run(
            [str(linkbcs_path)],
            cwd=exp_dir,
            env=env,
            check=True,
            capture_output=True,
            text=True,
            timeout=300  # 5 minute timeout
        )
        
        # Log stdout at debug level
        if result.stdout:
            logger.debug("linkbcs output:")
            for line in result.stdout.strip().split('\n'):
                if line:
                    logger.debug(f"  {line}")
        
        logger.info("✓ linkbcs completed successfully")
        
    except subprocess.TimeoutExpired:
        logger.error("linkbcs script timed out after 5 minutes")
        raise
    
    except subprocess.CalledProcessError as e:
        logger.error("linkbcs script failed with non-zero exit code")
        logger.error(f"  Exit code: {e.returncode}")
        
        if e.stdout:
            logger.error("  stdout:")
            for line in e.stdout.strip().split('\n'):
                logger.error(f"    {line}")
        
        if e.stderr:
            logger.error("  stderr:")
            for line in e.stderr.strip().split('\n'):
                logger.error(f"    {line}")
        
        raise
    
    except FileNotFoundError:
        logger.error(f"linkbcs script not found: {linkbcs_path}")
        logger.error("Script generation may have failed")
        raise


def verify_boundary_conditions(input_dir: Path, 
                               component_handlers: Dict) -> Dict[str, bool]:
    """
    Verify that boundary conditions were linked successfully
    
    Optional verification step - can be called after linking
    
    Args:
        input_dir: Input directory containing BCs
        component_handlers: Component handlers to check
    
    Returns:
        Dict of component_id -> verification_passed
    """
    logger.info("\nVerifying boundary conditions...")
    
    verification_results = {}
    
    for comp_id, handler in component_handlers.items():
        logger.debug(f"Verifying {comp_id} BCs...")
        
        # Check if handler provides verification method
        if hasattr(handler, 'verify_boundary_conditions'):
            try:
                is_valid = handler.verify_boundary_conditions(input_dir)
                verification_results[comp_id] = is_valid
                
                if is_valid:
                    logger.info(f"  ✓ {comp_id}: BCs verified")
                else:
                    logger.warning(f"  ⚠ {comp_id}: BC verification failed")
            
            except Exception as e:
                logger.error(f"  ✗ {comp_id}: Verification error: {e}")
                verification_results[comp_id] = False
        else:
            # No verification method - assume OK
            logger.debug(f"  {comp_id}: No verification method (skipped)")
            verification_results[comp_id] = None
    
    return verification_results


def summarize_boundary_conditions(input_dir: Path) -> Dict[str, Any]:
    """
    Generate summary of linked boundary conditions
    
    Useful for logging and metadata
    
    Args:
        input_dir: Input directory to analyze
    
    Returns:
        Summary dict with file counts, sizes, etc.
    """
    logger.debug(f"Analyzing boundary conditions in {input_dir}")
    
    summary = {
        'total_files': 0,
        'total_size_gb': 0,
        'symlinks': 0,
        'regular_files': 0,
        'by_component': {},
    }
    
    if not input_dir.exists():
        logger.warning(f"Input directory does not exist: {input_dir}")
        return summary
    
    # Walk directory tree
    for item in input_dir.rglob('*'):
        if item.is_file() or item.is_symlink():
            summary['total_files'] += 1
            
            if item.is_symlink():
                summary['symlinks'] += 1
            else:
                summary['regular_files'] += 1
                summary['total_size_gb'] += item.stat().st_size / (1024**3)
            
            # Categorize by parent directory
            parent_name = item.parent.name
            if parent_name not in summary['by_component']:
                summary['by_component'][parent_name] = 0
            summary['by_component'][parent_name] += 1
    
    logger.debug(f"BC summary: {summary['total_files']} files, "
                f"{summary['symlinks']} symlinks, "
                f"{summary['total_size_gb']:.2f} GB copied")
    
    return summary
```

## Usage in Experiment Builder

```python
# make_experiment.py (showing how link_bcs is called)

class ExperimentBuilder:
    
    def link_boundary_conditions(self):
        """
        Step 6: Link boundary conditions
        
        Delegates to setup_steps.link_bcs module
        """
        from setup_steps import link_bcs
        
        # Main linking
        link_bcs.link_all_boundary_conditions(
            self.exp_dir,
            self.config,
            self.handlers
        )
        
        # Optional: Verify BCs were linked correctly
        if self.config.get('verify_boundary_conditions', False):
            logger.info("\nVerifying boundary conditions...")
            results = link_bcs.verify_boundary_conditions(
                self.exp_dir / "input",
                self.handlers
            )
            
            failed = [comp for comp, result in results.items() if result is False]
            if failed:
                logger.warning(f"BC verification failed for: {', '.join(failed)}")
        
        # Optional: Generate summary for metadata
        summary = link_bcs.summarize_boundary_conditions(self.exp_dir / "input")
        self.bc_summary = summary
        
        logger.debug(f"Total BC files: {summary['total_files']}")
        logger.debug(f"Total BC size: {summary['total_size_gb']:.2f} GB")
```

## Complete Example with All Logging

```python
# components/ocean/mom6/config_handler.py (complete with logging)

import logging
from pathlib import Path
from typing import Dict, Any, List
import shutil

from component_interface import ComponentConfigHandler
from exceptions import ConfigurationError

logger = logging.getLogger('esm_scripting.mom6')


class MOM6ConfigHandler(ComponentConfigHandler):
    """MOM6 configuration handler with comprehensive logging"""
    
    def __init__(self, component_id: str, config: Dict[str, Any], model_root: Path):
        super().__init__(component_id, config, model_root)
        logger.debug(f"Initialized MOM6 handler")
        logger.debug(f"  Model root: {model_root}")
        logger.debug(f"  Component dir: {self.component_dir}")
    
    def _get_component_path(self) -> str:
        return "ocean/mom6"
    
    def link_boundary_conditions(self, input_dir: Path) -> None:
        """Link MOM6 boundary conditions with comprehensive logging"""
        
        logger.info("Linking MOM6 boundary conditions...")
        
        # Get grid configuration
        grid_choice = self.get_config('grid.choice')
        if not grid_choice:
            logger.error("MOM6 grid.choice is required but not specified")
            raise ConfigurationError("MOM6 grid.choice is required")
        
        logger.debug(f"Grid choice: {grid_choice}")
        
        if grid_choice == 'custom':
            logger.warning("Custom grid selected - manual BC setup required")
            self._handle_custom_grid_bcs(input_dir)
            return
        
        # Load grid catalog
        logger.debug("Loading MOM6 grid catalog...")
        catalog = self._load_grid_catalog()
        
        if grid_choice not in catalog['grids']:
            logger.error(f"Unknown grid choice: {grid_choice}")
            logger.error(f"Available grids: {list(catalog['grids'].keys())}")
            raise ConfigurationError(f"Unknown MOM6 grid: {grid_choice}")
        
        grid_info = catalog['grids'][grid_choice]
        logger.info(f"Using grid: {grid_info['name']} ({grid_info['IM']}x{grid_info['JM']})")
        
        # Get BC information
        bc_info = grid_info.get('boundary_conditions', {})
        if not bc_info:
            logger.warning(f"No BC information in catalog for {grid_choice}")
            logger.warning("BC linking may be incomplete")
            bc_info = {}
        
        # Determine BC base directory
        bc_base = self._get_bc_base_path()
        logger.debug(f"BC base path: {bc_base}")
        
        bc_path = bc_info.get('base_path', f"MOM6/{grid_info['IM']}x{grid_info['JM']}")
        mom6_bc_source = bc_base / bc_path
        
        logger.debug(f"BC source directory: {mom6_bc_source}")
        
        # Verify BC directory exists
        if not mom6_bc_source.exists():
            logger.error(f"BC directory not found: {mom6_bc_source}")
            self._handle_missing_bcs(mom6_bc_source, grid_choice, grid_info)
            return
        
        # Create MOM6 input directory
        mom6_input_dir = input_dir / "INPUT"
        mom6_input_dir.mkdir(exist_ok=True)
        logger.debug(f"MOM6 input directory: {mom6_input_dir}")
        
        # Link files by category
        stats = {}
        
        try:
            logger.debug("Linking grid files...")
            stats['grid'] = self._link_grid_files(
                mom6_bc_source, mom6_input_dir, bc_info
            )
            logger.debug(f"  Linked {stats['grid']} grid files")
            
            logger.debug("Linking initial conditions...")
            stats['initial_conditions'] = self._link_initial_conditions(
                mom6_bc_source, mom6_input_dir, bc_info
            )
            logger.debug(f"  Linked {stats['initial_conditions']} IC files")
            
            logger.debug("Linking forcing files...")
            stats['forcing'] = self._link_forcing_files(
                mom6_bc_source, mom6_input_dir, bc_info
            )
            logger.debug(f"  Linked {stats['forcing']} forcing files")
            
            # Optional: tides
            if self.get_config('physics.use_tides', False):
                logger.info("Tides enabled - linking tidal forcing")
                stats['tides'] = self._link_tidal_forcing(bc_base, mom6_input_dir)
                logger.debug(f"  Linked {stats['tides']} tidal files")
            else:
                logger.debug("Tides not enabled - skipping tidal forcing")
        
        except Exception as e:
            logger.error(f"Error during BC linking: {e}", exc_info=True)
            raise
        
        # Success report
        total_linked = sum(stats.values())
        logger.info(f"✓ Linked {total_linked} MOM6 files")
        
        for category, count in stats.items():
            if count > 0:
                logger.info(f"  • {category}: {count} files")
        
        logger.info(f"  Source: {mom6_bc_source}")
        logger.info(f"  Target: {mom6_input_dir}")
    
    def _link_grid_files(self, source_dir: Path, target_dir: Path,
                        bc_info: Dict) -> int:
        """Link grid files specified in BC info"""
        
        grid_files = bc_info.get('grid_files', [
            'grid_spec.nc',
            'ocean_topog.nc', 
            'ocean_hgrid.nc'
        ])
        
        logger.debug(f"Grid files to link: {grid_files}")
        
        linked_count = 0
        
        for filename in grid_files:
            source_file = source_dir / filename
            target_file = target_dir / filename
            
            if source_file.exists():
                if target_file.is_symlink() or target_file.exists():
                    target_file.unlink()
                target_file.symlink_to(source_file)
                linked_count += 1
                logger.debug(f"    Linked: {filename}")
            else:
                # Try INPUT subdirectory (common pattern)
                source_file_alt = source_dir / "INPUT" / filename
                if source_file_alt.exists():
                    if target_file.is_symlink() or target_file.exists():
                        target_file.unlink()
                    target_file.symlink_to(source_file_alt)
                    linked_count += 1
                    logger.debug(f"    Linked: {filename} (from INPUT/)")
                else:
                    logger.warning(f"    Grid file not found: {filename}")
        
        return linked_count
    
    def _link_initial_conditions(self, source_dir: Path, target_dir: Path,
                                bc_info: Dict) -> int:
        """Link initial condition files"""
        
        # Check if cold start
        start_type = self.get_global_config('simulation.start_type', 'cold')
        logger.debug(f"Start type: {start_type}")
        
        if start_type != 'cold':
            logger.info("  Warm start - using restart files (no ICs needed)")
            return 0
        
        logger.debug("Cold start - linking initial conditions")
        
        ic_subdir = source_dir / "INPUT"
        ic_files = bc_info.get('initial_conditions', [
            'ocean_temp_salt.res.nc',
            'ocean_velocity.res.nc',
            'ocean_sbc.res.nc',
            'MOM.res.nc',
        ])
        
        if not ic_subdir.exists():
            logger.warning(f"IC subdirectory not found: {ic_subdir}")
            # Try source_dir itself
            ic_subdir = source_dir
        
        linked_count = 0
        
        for filename in ic_files:
            source_file = ic_subdir / filename
            target_file = target_dir / filename
            
            if source_file.exists():
                if target_file.is_symlink() or target_file.exists():
                    target_file.unlink()
                target_file.symlink_to(source_file)
                linked_count += 1
                logger.debug(f"    Linked IC: {filename}")
            else:
                logger.warning(f"    IC file not found: {filename}")
        
        if linked_count == 0:
            logger.warning("No initial condition files linked")
            logger.warning("Model may fail to start if restarts not provided")
        
        return linked_count
    
    def _link_forcing_files(self, source_dir: Path, target_dir: Path,
                           bc_info: Dict) -> int:
        """Link forcing files for MOM6"""
        
        # Check if this is a coupled run
        is_coupled = self._is_coupled_run()
        logger.debug(f"Coupled run: {is_coupled}")
        
        if is_coupled:
            logger.debug("Coupled run - forcing from atmosphere via coupler")
            return 0
        
        # Uncoupled - need forcing files
        logger.debug("Uncoupled run - linking forcing files")
        
        forcing_dir = source_dir / "FORCING"
        if not forcing_dir.exists():
            logger.warning(f"Forcing directory not found: {forcing_dir}")
            logger.warning("Uncoupled run requires forcing files")
            return 0
        
        forcing_files = [
            'taux.nc',
            'tauy.nc',
            'q_flux.nc',
            'swflx.nc',
            'lw_flux.nc',
            'precip.nc',
            'runoff.nc',
        ]
        
        linked_count = 0
        for filename in forcing_files:
            source_file = forcing_dir / filename
            target_file = target_dir / filename
            
            if source_file.exists():
                if target_file.is_symlink() or target_file.exists():
                    target_file.unlink()
                target_file.symlink_to(source_file)
                linked_count += 1
                logger.debug(f"    Linked forcing: {filename}")
            else:
                logger.warning(f"    Forcing file not found: {filename}")
        
        return linked_count
    
    def _link_tidal_forcing(self, bc_base: Path, target_dir: Path) -> int:
        """Link tidal forcing data"""
        
        tidal_dir = bc_base / "tides"
        logger.debug(f"Tidal directory: {tidal_dir}")
        
        if not tidal_dir.exists():
            logger.warning(f"Tidal forcing not found: {tidal_dir}")
            logger.warning("Tides are enabled but forcing data is missing")
            return 0
        
        # Link entire tides directory
        tides_target = target_dir / "tides"
        
        if tides_target.exists():
            if tides_target.is_symlink():
                tides_target.unlink()
                logger.debug("Removed existing tides symlink")
            else:
                shutil.rmtree(tides_target)
                logger.debug("Removed existing tides directory")
        
        tides_target.symlink_to(tidal_dir)
        
        # Count files
        tidal_file_count = len(list(tidal_dir.glob("*.nc")))
        logger.debug(f"Linked tides directory with {tidal_file_count} files")
        
        return tidal_file_count
    
    def _handle_custom_grid_bcs(self, input_dir: Path) -> None:
        """Handle custom grid boundary conditions"""
        
        logger.warning("Custom grid selected")
        logger.info("You must provide boundary condition files manually")
        
        mom6_input_dir = input_dir / "INPUT"
        mom6_input_dir.mkdir(exist_ok=True)
        
        logger.info(f"  Place files in: {mom6_input_dir}")
        logger.info("  Required files:")
        logger.info("    - grid_spec.nc")
        logger.info("    - ocean_topog.nc")
        logger.info("    - ocean_temp_salt.res.nc (for cold start)")
        
        # Create README
        readme = mom6_input_dir / "README_CUSTOM_GRID.txt"
        with open(readme, 'w') as f:
            f.write("Custom MOM6 Grid - Boundary Conditions Required\n")
            f.write("=" * 60 + "\n\n")
            f.write("You selected a custom grid configuration.\n")
            f.write("Please provide the following files in this directory:\n\n")
            f.write("Required:\n")
            f.write("  - grid_spec.nc (grid specification)\n")
            f.write("  - ocean_topog.nc (bathymetry/topography)\n")
            f.write("  - ocean_hgrid.nc (horizontal grid)\n\n")
            f.write("For cold start:\n")
            f.write("  - ocean_temp_salt.res.nc (initial T/S)\n")
            f.write("  - ocean_velocity.res.nc (initial U/V)\n")
            f.write("  - ocean_sbc.res.nc (surface boundary conditions)\n\n")
        
        logger.info(f"  Created README: {readme}")
    
    def _handle_missing_bcs(self, expected_path: Path, 
                           grid_choice: str, grid_info: Dict) -> None:
        """Handle missing boundary conditions"""
        
        logger.error("Boundary conditions not found")
        logger.error(f"  Expected: {expected_path}")
        logger.error(f"  Grid: {grid_choice} ({grid_info['IM']}x{grid_info['JM']})")
        logger.info("")
        logger.info("Possible solutions:")
        logger.info("  1. Check that BC path is correct for your site")
        logger.info("  2. Set paths.boundary_conditions in your config")
        logger.info("  3. Contact your system administrator")
        logger.info("  4. Generate BCs using make_bcs tools")
        
        # Create marker file
        marker = expected_path.parent / f"MISSING_BCS_{grid_choice}.txt"
        marker.parent.mkdir(parents=True, exist_ok=True)
        with open(marker, 'w') as f:
            f.write(f"Boundary conditions for {grid_choice} not found\n")
            f.write(f"Expected at: {expected_path}\n")
        
        logger.debug(f"Created marker file: {marker}")
    
    def _is_coupled_run(self) -> bool:
        """Check if this is a coupled atmosphere-ocean run"""
        components = self.get_global_config('components', {})
        atmosphere = components.get('atmosphere')
        is_coupled = atmosphere is not None and atmosphere != 'none'
        logger.debug(f"Coupled run check: {is_coupled}")
        return is_coupled
    
    def _get_bc_base_path(self) -> Path:
        """Get boundary condition base path"""
        
        # Try user config first
        bc_base = self.get_global_config('paths.boundary_conditions')
        if bc_base:
            logger.debug(f"Using user-specified BC base: {bc_base}")
            return Path(bc_base)
        
        # Site-specific defaults
        site = self.get_global_config('system.site', 'NCCS')
        logger.debug(f"Site: {site}")
        
        site_paths = {
            'NCCS': Path('/discover/nobackup/projects/gmao/ssd/aogcm/ocean_bcs'),
            'NAS': Path('/nobackup/gmao_SIteam/ModelData/bcs_shared/make_bcs_inputs/ocean'),
        }
        
        bc_base = site_paths.get(site, site_paths['NCCS'])
        logger.debug(f"Using site default BC base: {bc_base}")
        
        return bc_base
```

## Log Output Examples

### Normal run (INFO level):
```
INFO: ======================================================================
INFO: Step 6: Linking Boundary Conditions
INFO: ======================================================================
INFO: Generating linkbcs script for shared boundary conditions...
INFO: ✓ linkbcs completed successfully
INFO: 
INFO: Component: geos_agcm
INFO: Linking atmosphere boundary conditions...
INFO: ✓ Linked 45 atmosphere files
INFO: 
INFO: Component: mom6
INFO: Linking MOM6 boundary conditions...
INFO: Using grid: 1 degree Mercator (360x200)
INFO: ✓ Linked 18 MOM6 files
INFO:   • grid: 3 files
INFO:   • initial_conditions: 4 files
INFO:   • forcing: 0 files
INFO:   Source: /discover/nobackup/.../MOM6/360x200
INFO:   Target: /discover/.../input/INPUT
INFO: 
INFO: BC linking summary: 3 succeeded, 0 failed
INFO: ✓ All boundary conditions linked successfully
```

### Verbose run (DEBUG level):
```
DEBUG: Loading MOM6 grid catalog...
DEBUG: Grid choice: 1deg
DEBUG: BC base path: /discover/nobackup/projects/gmao/ssd/aogcm/ocean_bcs
DEBUG: Site: NCCS
DEBUG: Using site default BC base: /discover/nobackup/projects/gmao/ssd/aogcm/ocean_bcs
DEBUG: BC source directory: /discover/.../ocean_bcs/MOM6/360x200
DEBUG: MOM6 input directory: /discover/.../input/INPUT
DEBUG: Linking grid files...
DEBUG: Grid files to link: ['grid_spec.nc', 'ocean_topog.nc', 'ocean_hgrid.nc']
DEBUG:     Linked: grid_spec.nc
DEBUG:     Linked: ocean_topog.nc
DEBUG:     Linked: ocean_hgrid.nc
DEBUG:   Linked 3 grid files
DEBUG: Linking initial conditions...
DEBUG: Start type: cold
DEBUG: Cold start - linking initial conditions
DEBUG:     Linked IC: ocean_temp_salt.res.nc
DEBUG:     Linked IC: ocean_velocity.res.nc
DEBUG:     Linked IC: ocean_sbc.res.nc
DEBUG:     Linked IC: MOM.res.nc
DEBUG:   Linked 4 IC files
DEBUG: Tides not enabled - skipping tidal forcing
INFO: ✓ Linked 18 MOM6 files
```

This gives you much better control over verbosity and proper log file support!


**User**
I may need a standalone driver for linkbcs.   It's primary input will be the yaml file generated by the wizard.


**ChatGSFC**
Good point! The `linkbcs` functionality should be callable independently. Here's a standalone driver:

```python
#!/usr/bin/env python3
# link_boundary_conditions.py
"""
Standalone driver for linking boundary conditions

Can be called independently or as part of make_experiment.py workflow.

Usage:
    python link_boundary_conditions.py experiment_config.yaml
    python link_boundary_conditions.py experiment_config.yaml --experiment-dir /path/to/exp
    python link_boundary_conditions.py experiment_config.yaml --component mom6
"""

import argparse
import logging
import sys
from pathlib import Path
import yaml

from logging_config import setup_logging
from component_manager import ComponentManager
from setup_steps import link_bcs

logger = logging.getLogger('esm_scripting.link_bcs_driver')


def main():
    parser = argparse.ArgumentParser(
        description='Link boundary conditions for ESM experiment',
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
Examples:
  # Link all BCs for experiment
  %(prog)s my_config.yaml
  
  # Link BCs to specific experiment directory
  %(prog)s my_config.yaml --experiment-dir /discover/nobackup/user/exp_001
  
  # Link BCs for specific component only
  %(prog)s my_config.yaml --component mom6
  
  # Verbose output with log file
  %(prog)s my_config.yaml --verbose --log-file link_bcs.log
  
  # Re-link BCs (force overwrite)
  %(prog)s my_config.yaml --force
        """
    )
    
    parser.add_argument('config', type=Path,
                       help='Experiment configuration YAML file (from wizard)')
    
    parser.add_argument('--experiment-dir', type=Path,
                       help='Experiment directory (default: derived from config)')
    
    parser.add_argument('--component', type=str,
                       help='Link BCs for specific component only')
    
    parser.add_argument('--registry', type=Path, default='registry.yaml',
                       help='Component registry file')
    
    parser.add_argument('--model-root', type=Path,
                       help='Model installation directory (default: $MODEL_ROOT)')
    
    parser.add_argument('--skip-linkbcs', action='store_true',
                       help='Skip global linkbcs script (only component BCs)')
    
    parser.add_argument('--force', '-f', action='store_true',
                       help='Force overwrite of existing links')
    
    parser.add_argument('--verify', action='store_true',
                       help='Verify BCs after linking')
    
    parser.add_argument('--dry-run', '-n', action='store_true',
                       help='Show what would be linked without doing it')
    
    parser.add_argument('--verbose', '-v', action='store_true',
                       help='Verbose output (DEBUG level)')
    
    parser.add_argument('--log-file', type=Path,
                       help='Write log to file')
    
    parser.add_argument('--log-level', default='INFO',
                       choices=['DEBUG', 'INFO', 'WARNING', 'ERROR'],
                       help='Logging level')
    
    args = parser.parse_args()
    
    # Setup logging
    setup_logging(
        log_level=args.log_level,
        log_file=args.log_file,
        verbose=args.verbose
    )
    
    logger.info("ESM Boundary Condition Linker")
    logger.info(f"Configuration: {args.config}")
    
    # Load configuration
    if not args.config.exists():
        logger.error(f"Configuration file not found: {args.config}")
        sys.exit(1)
    
    with open(args.config) as f:
        config = yaml.safe_load(f)
    
    # Determine experiment directory
    if args.experiment_dir:
        exp_dir = args.experiment_dir
        logger.info(f"Using specified experiment directory: {exp_dir}")
    else:
        # Derive from config
        exp_name = config.get('experiment', {}).get('name')
        if not exp_name:
            logger.error("Cannot determine experiment name from config")
            logger.error("Use --experiment-dir to specify explicitly")
            sys.exit(1)
        
        exp_root = Path(config.get('paths', {}).get('experiment_root', './experiments'))
        exp_dir = exp_root / exp_name
        logger.info(f"Derived experiment directory: {exp_dir}")
    
    if not exp_dir.exists():
        logger.error(f"Experiment directory does not exist: {exp_dir}")
        logger.error("Run make_experiment.py first to create the experiment")
        sys.exit(1)
    
    # Determine model root
    if args.model_root:
        model_root = args.model_root
    else:
        import os
        model_root = Path(os.environ.get('MODEL_ROOT', Path.cwd()))
    
    logger.debug(f"Model root: {model_root}")
    
    # Initialize component manager
    registry_path = model_root / args.registry
    if not registry_path.exists():
        logger.error(f"Registry not found: {registry_path}")
        sys.exit(1)
    
    component_mgr = ComponentManager(str(registry_path), model_root)
    
    # Determine which components to link BCs for
    if args.component:
        # Single component
        active_components = [args.component]
        logger.info(f"Linking BCs for component: {args.component}")
    else:
        # All active components
        active_components = component_mgr.get_active_components(config)
        logger.info(f"Linking BCs for all active components: {', '.join(active_components)}")
    
    # Load component handlers
    handlers = {}
    for comp_id in active_components:
        try:
            handler = component_mgr.load_component_handler(comp_id, config)
            handlers[comp_id] = handler
            logger.debug(f"Loaded handler for {comp_id}")
        except Exception as e:
            logger.error(f"Failed to load handler for {comp_id}: {e}")
            sys.exit(1)
    
    # Dry run mode
    if args.dry_run:
        logger.info("\n=== DRY RUN MODE ===")
        logger.info("Would link boundary conditions for:")
        for comp_id in handlers.keys():
            logger.info(f"  • {comp_id}")
        logger.info("\nNo files will be modified.")
        sys.exit(0)
    
    # Link boundary conditions
    try:
        input_dir = exp_dir / "input"
        input_dir.mkdir(exist_ok=True)
        
        # Run linkbcs script (unless skipped)
        if not args.skip_linkbcs and not args.component:
            logger.info("\nGenerating and running linkbcs script...")
            link_bcs._generate_and_run_linkbcs(exp_dir, config)
        elif args.skip_linkbcs:
            logger.info("Skipping global linkbcs script (--skip-linkbcs)")
        elif args.component:
            logger.info("Skipping global linkbcs script (component-specific mode)")
        
        # Link component BCs
        logger.info("\nLinking component boundary conditions...")
        
        success_count = 0
        failure_count = 0
        
        for comp_id, handler in handlers.items():
            try:
                logger.info(f"\nComponent: {comp_id}")
                handler.link_boundary_conditions(input_dir)
                success_count += 1
            except Exception as e:
                logger.error(f"Failed to link BCs for {comp_id}: {e}", exc_info=args.verbose)
                failure_count += 1
        
        # Summary
        logger.info("")
        logger.info(f"Summary: {success_count} succeeded, {failure_count} failed")
        
        if failure_count > 0:
            logger.warning("Some boundary conditions could not be linked")
            sys.exit(1)
        
        # Verify if requested
        if args.verify:
            logger.info("\nVerifying boundary conditions...")
            results = link_bcs.verify_boundary_conditions(input_dir, handlers)
            
            failed = [comp for comp, result in results.items() if result is False]
            if failed:
                logger.error(f"Verification failed for: {', '.join(failed)}")
                sys.exit(1)
            else:
                logger.info("✓ All boundary conditions verified")
        
        logger.info("\n✓ Boundary condition linking complete")
        
    except Exception as e:
        logger.error(f"Fatal error: {e}", exc_info=True)
        sys.exit(1)


if __name__ == '__main__':
    main()
```

## Usage Examples

```bash
# Basic usage - link all BCs from wizard config
python link_boundary_conditions.py my_experiment.yaml

# Link to specific experiment directory
python link_boundary_conditions.py my_experiment.yaml \
    --experiment-dir /discover/nobackup/user/experiments/test_001

# Link BCs for only MOM6 (useful for re-linking one component)
python link_boundary_conditions.py my_experiment.yaml --component mom6

# Verbose output with log file
python link_boundary_conditions.py my_experiment.yaml \
    --verbose --log-file link_bcs.log

# Dry run - see what would be linked
python link_boundary_conditions.py my_experiment.yaml --dry-run

# Force re-link (overwrite existing)
python link_boundary_conditions.py my_experiment.yaml --force

# Link and verify
python link_boundary_conditions.py my_experiment.yaml --verify

# Skip global linkbcs script, only do component-specific linking
python link_boundary_conditions.py my_experiment.yaml --skip-linkbcs
```

## Integration with make_experiment.py

```python
# make_experiment.py

class ExperimentBuilder:
    
    def link_boundary_conditions(self):
        """
        Step 6: Link boundary conditions
        
        Can also be run standalone via link_boundary_conditions.py
        """
        logger.info("\nStep 6: Linking boundary conditions...")
        
        from setup_steps import link_bcs
        
        link_bcs.link_all_boundary_conditions(
            self.exp_dir,
            self.config,
            self.handlers
        )
        
        # Store BC summary in metadata
        self.bc_summary = link_bcs.summarize_boundary_conditions(
            self.exp_dir / "input"
        )
```

## Use Cases for Standalone Driver

### 1. Re-link after BC updates
```bash
# System admin updated boundary conditions
# Users can re-link without re-running entire setup
cd /discover/nobackup/user/experiments/my_exp
python $MODEL_ROOT/scripts/link_boundary_conditions.py \
    config/experiment_metadata.yaml --force
```

### 2. Fix single component BCs
```bash
# MOM6 BCs were corrupted or wrong version
python link_boundary_conditions.py config/experiment_metadata.yaml \
    --component mom6 --force
```

### 3. Debug BC linking issues
```bash
# Verbose mode to see exactly what's happening
python link_boundary_conditions.py my_config.yaml \
    --verbose --log-file debug_bcs.log
    
# Check the log
less debug_bcs.log
```

### 4. Testing new BC structure
```bash
# Dry run to see what would be linked
python link_boundary_conditions.py my_config.yaml --dry-run

# Link and verify
python link_boundary_conditions.py my_config.yaml --verify
```

## Wrapper Script for Convenience

```bash
#!/bin/bash
# scripts/relink_bcs.sh
# Convenience wrapper for re-linking boundary conditions

set -e

EXPERIMENT_DIR=${1:-.}
CONFIG_FILE="$EXPERIMENT_DIR/config/experiment_metadata.yaml"

if [ ! -f "$CONFIG_FILE" ]; then
    echo "Error: Config file not found: $CONFIG_FILE"
    echo "Usage: $0 [experiment_directory]"
    exit 1
fi

echo "Re-linking boundary conditions for experiment..."
echo "  Config: $CONFIG_FILE"
echo "  Experiment: $EXPERIMENT_DIR"
echo ""

python $MODEL_ROOT/scripts/link_boundary_conditions.py \
    "$CONFIG_FILE" \
    --experiment-dir "$EXPERIMENT_DIR" \
    --force \
    --verify

echo ""
echo "✓ Boundary conditions re-linked and verified"
```

Usage:
```bash
# From experiment directory
cd experiments/my_exp
$MODEL_ROOT/scripts/relink_bcs.sh

# Or specify experiment directory
$MODEL_ROOT/scripts/relink_bcs.sh experiments/my_exp
```

## Benefits of Standalone Driver

✅ **Independent operation** - Can run without full make_experiment  
✅ **Debugging** - Isolate BC linking issues  
✅ **Recovery** - Fix BC problems without full re-setup  
✅ **Flexibility** - Link specific components only  
✅ **Testing** - Test BC linking before full experiment setup  
✅ **Maintenance** - Re-link when BCs are updated  

This follows the same pattern as other modular setup steps - each can be run independently or as part of the orchestrated workflow.


**User**
experiment_dir is one of the outputs of the wizard.  Should it also be a command line argument?


**ChatGSFC**
Great catch! You're right - there's a logical issue here. Let me think through this:

## The Problem

The wizard generates a config that contains paths like `experiment_root`, but the **actual experiment directory doesn't exist yet** until `make_experiment.py` creates it.

So we have two scenarios:

### Scenario 1: Running as part of make_experiment.py
- `make_experiment.py` creates the experiment directory
- Then calls BC linking
- Experiment directory is known and exists

### Scenario 2: Standalone BC linking (re-linking)
- Experiment already exists (created previously)
- User wants to re-link BCs
- Need to find the existing experiment directory

## Solution: Make experiment-dir Optional

```python
#!/usr/bin/env python3
# link_boundary_conditions.py (revised)

def main():
    parser = argparse.ArgumentParser(
        description='Link boundary conditions for ESM experiment',
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
Examples:
  # Called by make_experiment.py (experiment being created)
  %(prog)s my_config.yaml --experiment-dir /path/to/new/exp
  
  # Standalone re-linking (experiment already exists)
  %(prog)s /path/to/exp/config/experiment_metadata.yaml
  
  # Re-link specific component
  %(prog)s /path/to/exp/config/experiment_metadata.yaml --component mom6
        """
    )
    
    parser.add_argument('config', type=Path,
                       help='Experiment configuration YAML file')
    
    parser.add_argument('--experiment-dir', type=Path,
                       help='Experiment directory. Required if experiment not yet created. '
                            'If config is inside experiment, auto-detected.')
    
    parser.add_argument('--component', type=str,
                       help='Link BCs for specific component only')
    
    parser.add_argument('--registry', type=Path, default='registry.yaml',
                       help='Component registry file')
    
    parser.add_argument('--model-root', type=Path,
                       help='Model installation directory (default: $MODEL_ROOT)')
    
    parser.add_argument('--force', '-f', action='store_true',
                       help='Force overwrite of existing links')
    
    parser.add_argument('--verify', action='store_true',
                       help='Verify BCs after linking')
    
    parser.add_argument('--dry-run', '-n', action='store_true',
                       help='Show what would be linked without doing it')
    
    parser.add_argument('--verbose', '-v', action='store_true',
                       help='Verbose output')
    
    parser.add_argument('--log-file', type=Path,
                       help='Write log to file')
    
    args = parser.parse_args()
    
    # Setup logging
    setup_logging(
        log_level='DEBUG' if args.verbose else 'INFO',
        log_file=args.log_file,
        verbose=args.verbose
    )
    
    logger.info("ESM Boundary Condition Linker")
    
    # Load configuration
    if not args.config.exists():
        logger.error(f"Configuration file not found: {args.config}")
        sys.exit(1)
    
    logger.info(f"Configuration: {args.config}")
    
    with open(args.config) as f:
        config = yaml.safe_load(f)
    
    # Determine experiment directory
    exp_dir = _determine_experiment_directory(args.config, args.experiment_dir, config)
    
    if not exp_dir:
        logger.error("Cannot determine experiment directory")
        logger.error("Use --experiment-dir to specify explicitly")
        sys.exit(1)
    
    logger.info(f"Experiment directory: {exp_dir}")
    
    # Check if experiment directory exists
    if not exp_dir.exists():
        if args.experiment_dir:
            # User specified a directory that doesn't exist - create it
            logger.info("Experiment directory does not exist - creating...")
            exp_dir.mkdir(parents=True, exist_ok=True)
        else:
            logger.error(f"Experiment directory does not exist: {exp_dir}")
            logger.error("Run make_experiment.py first, or use --experiment-dir")
            sys.exit(1)
    
    # Ensure input directory exists
    input_dir = exp_dir / "input"
    if not input_dir.exists():
        logger.info(f"Creating input directory: {input_dir}")
        input_dir.mkdir(parents=True, exist_ok=True)
    
    # Determine model root
    if args.model_root:
        model_root = args.model_root
    else:
        import os
        model_root = Path(os.environ.get('MODEL_ROOT', Path.cwd()))
    
    logger.debug(f"Model root: {model_root}")
    
    # Initialize component manager
    registry_path = model_root / args.registry
    if not registry_path.exists():
        logger.error(f"Registry not found: {registry_path}")
        sys.exit(1)
    
    component_mgr = ComponentManager(str(registry_path), model_root)
    
    # Determine which components to process
    if args.component:
        active_components = [args.component]
        logger.info(f"Component-specific mode: {args.component}")
    else:
        active_components = component_mgr.get_active_components(config)
        logger.info(f"Active components: {', '.join(active_components)}")
    
    # Load handlers
    handlers = {}
    for comp_id in active_components:
        try:
            handler = component_mgr.load_component_handler(comp_id, config)
            handlers[comp_id] = handler
            logger.debug(f"Loaded handler for {comp_id}")
        except Exception as e:
            logger.error(f"Failed to load handler for {comp_id}: {e}")
            sys.exit(1)
    
    # Dry run
    if args.dry_run:
        logger.info("\n" + "=" * 70)
        logger.info("DRY RUN MODE")
        logger.info("=" * 70)
        logger.info(f"\nWould link boundary conditions to: {input_dir}")
        logger.info("\nComponents:")
        for comp_id in handlers.keys():
            logger.info(f"  • {comp_id}")
        logger.info("\nNo files will be modified.")
        sys.exit(0)
    
    # Link boundary conditions
    try:
        logger.info("\n" + "=" * 70)
        logger.info("Linking Boundary Conditions")
        logger.info("=" * 70)
        
        # Run linkbcs script if not skipped
        if not args.skip_linkbcs and not args.component:
            link_bcs._generate_and_run_linkbcs(exp_dir, config)
        
        # Link component BCs
        success_count = 0
        failure_count = 0
        
        for comp_id, handler in handlers.items():
            try:
                logger.info(f"\nComponent: {comp_id}")
                handler.link_boundary_conditions(input_dir)
                success_count += 1
            except Exception as e:
                logger.error(f"Failed to link BCs for {comp_id}: {e}", 
                           exc_info=args.verbose)
                failure_count += 1
        
        # Summary
        logger.info("")
        logger.info("=" * 70)
        logger.info(f"Summary: {success_count} succeeded, {failure_count} failed")
        
        if failure_count > 0:
            logger.warning("Some boundary conditions could not be linked")
            logger.error("BC linking incomplete")
            sys.exit(1)
        
        # Verify if requested
        if args.verify:
            logger.info("\nVerifying boundary conditions...")
            results = link_bcs.verify_boundary_conditions(input_dir, handlers)
            
            failed = [comp for comp, result in results.items() if result is False]
            if failed:
                logger.error(f"Verification failed for: {', '.join(failed)}")
                sys.exit(1)
            else:
                logger.info("✓ All boundary conditions verified")
        
        logger.info("\n✓ Boundary condition linking complete")
        logger.info(f"  Input directory: {input_dir}")
        
    except KeyboardInterrupt:
        logger.warning("\nInterrupted by user")
        sys.exit(130)
    
    except Exception as e:
        logger.error(f"Fatal error: {e}", exc_info=True)
        sys.exit(1)


def _determine_experiment_directory(config_path: Path, 
                                    explicit_dir: Optional[Path],
                                    config: Dict[str, Any]) -> Optional[Path]:
    """
    Determine experiment directory from multiple sources
    
    Priority:
    1. Explicit --experiment-dir argument
    2. Auto-detect if config is inside experiment directory
    3. Derive from config (experiment_root + experiment.name)
    
    Args:
        config_path: Path to the config file
        explicit_dir: Explicitly specified directory (from --experiment-dir)
        config: Loaded configuration dict
    
    Returns:
        Experiment directory path, or None if cannot determine
    """
    # 1. Explicit argument (highest priority)
    if explicit_dir:
        logger.debug(f"Using explicit experiment directory: {explicit_dir}")
        return explicit_dir
    
    # 2. Auto-detect if config is inside experiment
    # Check if config is at experiment_dir/config/experiment_metadata.yaml
    if config_path.parent.name == 'config':
        potential_exp_dir = config_path.parent.parent
        
        # Verify it looks like an experiment directory
        if _looks_like_experiment_dir(potential_exp_dir):
            logger.debug(f"Auto-detected experiment directory: {potential_exp_dir}")
            return potential_exp_dir
    
    # 3. Derive from config
    exp_name = config.get('experiment', {}).get('name')
    if not exp_name:
        logger.warning("Cannot derive experiment directory: no experiment.name in config")
        return None
    
    # Try to get experiment_root from config
    exp_root = config.get('paths', {}).get('experiment_root')
    
    if not exp_root:
        # Try old location
        exp_root = config.get('experiment_root')
    
    if exp_root:
        # Expand variables if present
        exp_root_str = str(exp_root)
        if '${USER}' in exp_root_str:
            import os
            exp_root_str = exp_root_str.replace('${USER}', os.environ.get('USER', 'unknown'))
        
        exp_root = Path(exp_root_str)
        derived_dir = exp_root / exp_name
        
        logger.debug(f"Derived experiment directory: {derived_dir}")
        return derived_dir
    
    logger.warning("Cannot derive experiment directory: no experiment_root in config")
    return None


def _looks_like_experiment_dir(path: Path) -> bool:
    """
    Check if a path looks like an experiment directory
    
    Args:
        path: Path to check
    
    Returns:
        True if it has typical experiment structure
    """
    # Check for typical subdirectories
    expected_subdirs = ['config', 'scripts', 'input']
    
    found_count = sum(1 for subdir in expected_subdirs 
                     if (path / subdir).exists())
    
    # If at least 2 of the expected subdirs exist, probably an experiment
    return found_count >= 2
```

## Usage Patterns

### Pattern 1: During Initial Setup (Called by make_experiment.py)

```python
# make_experiment.py calls it with explicit directory
# The experiment directory is being created at this moment

exp_dir = Path('/discover/nobackup/user/experiments/new_exp_001')
exp_dir.mkdir(parents=True)

# Call BC linking with explicit directory
link_bcs.link_all_boundary_conditions(exp_dir, config, handlers)
```

### Pattern 2: Standalone Re-linking (Existing Experiment)

```bash
# User is in experiment directory
cd /discover/nobackup/user/experiments/existing_exp

# Config path relative to experiment - auto-detects experiment dir
python link_boundary_conditions.py config/experiment_metadata.yaml

# Or with explicit path
python link_boundary_conditions.py \
    /discover/nobackup/user/experiments/existing_exp/config/experiment_metadata.yaml
```

### Pattern 3: Remote Configuration

```bash
# User has config YAML but experiment is elsewhere
python link_boundary_conditions.py \
    ~/my_configs/test_run.yaml \
    --experiment-dir /discover/nobackup/user/experiments/test_run
```

## Updated make_experiment.py Integration

```python
# make_experiment.py

class ExperimentBuilder:
    
    def link_boundary_conditions(self):
        """
        Step 6: Link boundary conditions
        
        Note: At this point, self.exp_dir has been created by Step 2
        """
        logger.info("\nStep 6: Linking boundary conditions...")
        
        from setup_steps import link_bcs
        
        # Pass the experiment directory explicitly
        # (it was created in Step 2)
        link_bcs.link_all_boundary_conditions(
            exp_dir=self.exp_dir,  # Explicit - we know it exists
            config=self.config,
            component_handlers=self.handlers
        )
```

## Decision: Yes, Keep --experiment-dir as Optional Argument

**Rationale:**

1. **Called by make_experiment.py**: Passes explicit `--experiment-dir` (the directory it just created)

2. **Standalone re-linking**: 
   - If config is at `exp_dir/config/experiment_metadata.yaml` → auto-detect
   - Otherwise, user provides `--experiment-dir`

3. **Flexibility**: Supports both workflows cleanly

**The key insight:** The wizard config should contain **how to construct** the experiment path (experiment_root + experiment_name), but the actual directory only exists after `make_experiment.py` creates it.

Does this design work for your use case?


**User**
No.  Our workflow engine assumes that high level tasks basically only have 2 inputs:  a yaml config filename, and a datetime.   Link BCs is a high level task.


**ChatGSFC**
Ah, I understand now! Your workflow engine has a specific interface pattern. Let me revise:

## Revised: Standard Workflow Task Interface

```python
#!/usr/bin/env python3
# link_boundary_conditions.py
"""
Standalone driver for linking boundary conditions

Standard workflow task interface:
  Inputs: 
    1. YAML config filename
    2. datetime (optional)
  
  Everything else (including experiment_dir) comes from the config.

Usage:
    python link_boundary_conditions.py experiment_config.yaml
    python link_boundary_conditions.py experiment_config.yaml --datetime 20260110
"""

import argparse
import logging
import sys
from pathlib import Path
from datetime import datetime
import yaml
import os

from logging_config import setup_logging
from component_manager import ComponentManager
from setup_steps import link_bcs

logger = logging.getLogger('esm_scripting.link_bcs_driver')


def main():
    parser = argparse.ArgumentParser(
        description='Link boundary conditions for ESM experiment',
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
Examples:
  # Link BCs using config
  %(prog)s experiment_config.yaml
  
  # Link BCs for specific date
  %(prog)s experiment_config.yaml --datetime 20260110
  
  # Link only specific component
  %(prog)s experiment_config.yaml --component mom6
  
  # Verbose with log
  %(prog)s experiment_config.yaml --verbose --log-file link_bcs.log
        """
    )
    
    # Standard workflow interface: config + datetime
    parser.add_argument('config', type=Path,
                       help='Experiment configuration YAML file')
    
    parser.add_argument('--datetime', type=str,
                       help='Date/time for date-dependent BCs (YYYYMMDD or YYYYMMDDHHMMSS)')
    
    # Optional overrides (for special cases)
    parser.add_argument('--component', type=str,
                       help='Link BCs for specific component only')
    
    parser.add_argument('--skip-linkbcs', action='store_true',
                       help='Skip global linkbcs script')
    
    parser.add_argument('--force', '-f', action='store_true',
                       help='Force overwrite of existing links')
    
    parser.add_argument('--verify', action='store_true',
                       help='Verify BCs after linking')
    
    parser.add_argument('--dry-run', '-n', action='store_true',
                       help='Show what would be linked')
    
    parser.add_argument('--verbose', '-v', action='store_true',
                       help='Verbose output')
    
    parser.add_argument('--log-file', type=Path,
                       help='Write log to file')
    
    args = parser.parse_args()
    
    # Setup logging
    setup_logging(
        log_level='DEBUG' if args.verbose else 'INFO',
        log_file=args.log_file,
        verbose=args.verbose
    )
    
    logger.info("ESM Boundary Condition Linker")
    logger.info(f"Configuration: {args.config}")
    
    # Load configuration
    if not args.config.exists():
        logger.error(f"Configuration file not found: {args.config}")
        sys.exit(1)
    
    with open(args.config) as f:
        config = yaml.safe_load(f)
    
    # Extract experiment directory FROM CONFIG
    exp_dir = _get_experiment_dir_from_config(config)
    
    if not exp_dir:
        logger.error("Cannot determine experiment directory from config")
        logger.error("Config must contain either:")
        logger.error("  - paths.experiment_dir, OR")
        logger.error("  - paths.experiment_root + experiment.name")
        sys.exit(1)
    
    logger.info(f"Experiment directory: {exp_dir}")
    
    # Verify experiment directory exists
    if not exp_dir.exists():
        logger.error(f"Experiment directory does not exist: {exp_dir}")
        logger.error("Run make_experiment.py first to create the experiment")
        sys.exit(1)
    
    # Determine date/time for date-dependent BCs
    if args.datetime:
        bc_datetime = args.datetime
        logger.info(f"Using specified datetime: {bc_datetime}")
    else:
        # Get from config
        bc_datetime = _get_datetime_from_config(config)
        logger.info(f"Using datetime from config: {bc_datetime}")
    
    # Add datetime to config for BC linking
    config['_runtime'] = {
        'datetime': bc_datetime,
        'year': bc_datetime[:4] if bc_datetime else None,
    }
    
    # Determine model root
    model_root = _get_model_root_from_config(config)
    logger.debug(f"Model root: {model_root}")
    
    # Initialize component manager
    registry_path = model_root / 'registry.yaml'
    if not registry_path.exists():
        logger.error(f"Registry not found: {registry_path}")
        sys.exit(1)
    
    component_mgr = ComponentManager(str(registry_path), model_root)
    
    # Determine which components
    if args.component:
        active_components = [args.component]
        logger.info(f"Component-specific mode: {args.component}")
    else:
        active_components = component_mgr.get_active_components(config)
        logger.info(f"Active components: {', '.join(active_components)}")
    
    # Load handlers
    handlers = {}
    for comp_id in active_components:
        try:
            handler = component_mgr.load_component_handler(comp_id, config)
            handlers[comp_id] = handler
        except Exception as e:
            logger.error(f"Failed to load handler for {comp_id}: {e}")
            sys.exit(1)
    
    # Dry run
    if args.dry_run:
        logger.info("\n" + "=" * 70)
        logger.info("DRY RUN MODE")
        logger.info("=" * 70)
        _show_dry_run_info(exp_dir, handlers, bc_datetime)
        sys.exit(0)
    
    # Execute BC linking
    try:
        input_dir = exp_dir / "input"
        input_dir.mkdir(exist_ok=True)
        
        logger.info("\n" + "=" * 70)
        logger.info("Linking Boundary Conditions")
        logger.info("=" * 70)
        
        # Link BCs
        if not args.skip_linkbcs and not args.component:
            link_bcs._generate_and_run_linkbcs(exp_dir, config)
        
        # Component BCs
        success_count = 0
        failure_count = 0
        
        for comp_id, handler in handlers.items():
            try:
                logger.info(f"\nComponent: {comp_id}")
                handler.link_boundary_conditions(input_dir)
                success_count += 1
            except Exception as e:
                logger.error(f"Failed for {comp_id}: {e}", exc_info=args.verbose)
                failure_count += 1
        
        # Summary
        logger.info("")
        logger.info("=" * 70)
        logger.info(f"Summary: {success_count} succeeded, {failure_count} failed")
        
        if failure_count > 0:
            logger.error("BC linking incomplete")
            sys.exit(1)
        
        # Verify
        if args.verify:
            logger.info("\nVerifying...")
            results = link_bcs.verify_boundary_conditions(input_dir, handlers)
            failed = [c for c, r in results.items() if r is False]
            if failed:
                logger.error(f"Verification failed: {', '.join(failed)}")
                sys.exit(1)
            logger.info("✓ Verified")
        
        logger.info("\n✓ Complete")
        
    except KeyboardInterrupt:
        logger.warning("\nInterrupted")
        sys.exit(130)
    except Exception as e:
        logger.error(f"Fatal error: {e}", exc_info=True)
        sys.exit(1)


def _get_experiment_dir_from_config(config: Dict[str, Any]) -> Optional[Path]:
    """
    Extract experiment directory from configuration
    
    The config MUST contain enough info to determine the experiment directory.
    
    Options:
    1. paths.experiment_dir (explicit full path)
    2. paths.experiment_root + experiment.name (computed)
    
    Args:
        config: Loaded configuration
    
    Returns:
        Experiment directory path, or None if cannot determine
    """
    # Option 1: Explicit path
    exp_dir = config.get('paths', {}).get('experiment_dir')
    if exp_dir:
        logger.debug(f"Found explicit experiment_dir: {exp_dir}")
        return Path(exp_dir)
    
    # Option 2: Compute from root + name
    exp_root = config.get('paths', {}).get('experiment_root')
    exp_name = config.get('experiment', {}).get('name')
    
    if exp_root and exp_name:
        # Expand environment variables
        exp_root_str = str(exp_root)
        if '${USER}' in exp_root_str:
            exp_root_str = exp_root_str.replace('${USER}', os.environ.get('USER', 'unknown'))
        
        exp_dir = Path(exp_root_str) / exp_name
        logger.debug(f"Computed experiment_dir: {exp_dir}")
        return exp_dir
    
    # Cannot determine
    logger.error("Config must contain either:")
    logger.error("  paths.experiment_dir, OR")
    logger.error("  paths.experiment_root + experiment.name")
    return None


def _get_datetime_from_config(config: Dict[str, Any]) -> str:
    """
    Get datetime for BC linking from config
    
    Uses simulation start date by default
    
    Args:
        config: Loaded configuration
    
    Returns:
        Date string (YYYYMMDD or YYYYMMDDHHMMSS)
    """
    # Check if runtime datetime is already set
    runtime_dt = config.get('_runtime', {}).get('datetime')
    if runtime_dt:
        return runtime_dt
    
    # Use simulation start
    start_year = config.get('simulation', {}).get('start_year', 2000)
    start_month = config.get('simulation', {}).get('start_month', 1)
    start_day = config.get('simulation', {}).get('start_day', 1)
    
    return f"{start_year:04d}{start_month:02d}{start_day:02d}"


def _get_model_root_from_config(config: Dict[str, Any]) -> Path:
    """
    Get model root from config or environment
    
    Args:
        config: Loaded configuration
    
    Returns:
        Model root path
    """
    # Try config first
    model_root = config.get('paths', {}).get('model_root')
    if model_root:
        return Path(model_root)
    
    # Try environment
    if 'MODEL_ROOT' in os.environ:
        return Path(os.environ['MODEL_ROOT'])
    
    # Default to current directory (development mode)
    logger.warning("MODEL_ROOT not found in config or environment")
    logger.warning("Using current directory")
    return Path.cwd()


def _show_dry_run_info(exp_dir: Path, handlers: Dict, bc_datetime: str):
    """Show what would happen in dry run mode"""
    
    logger.info(f"\nWould link boundary conditions to: {exp_dir / 'input'}")
    logger.info(f"Using datetime: {bc_datetime}")
    logger.info("\nComponents:")
    
    for comp_id in handlers.keys():
        logger.info(f"  • {comp_id}")
    
    logger.info("\nNo files will be modified.")


if __name__ == '__main__':
    main()
```

## Updated Wizard Output

The wizard must now output the experiment directory path:

```python
# wizard.py (updated to include experiment_dir in config)

class ConfigWizard:
    
    def _build_hierarchical_config(self) -> Dict[str, Any]:
        """Build hierarchical config with all required paths"""
        
        config = {
            'experiment': {
                'name': self.answers.get('experiment_name'),
                # ...
            },
            'paths': {
                'experiment_root': self.answers.get('experiment_root', 
                                                    '/discover/nobackup/${USER}/experiments'),
                # Computed full path
                'experiment_dir': None,  # Will be computed below
                'boundary_conditions': self.answers.get('boundary_condition_base'),
                'model_root': self.answers.get('model_root', os.environ.get('MODEL_ROOT')),
            },
            # ... rest of config
        }
        
        # Compute full experiment directory path
        exp_root = config['paths']['experiment_root']
        exp_name = config['experiment']['name']
        
        # Expand variables
        if '${USER}' in exp_root:
            exp_root = exp_root.replace('${USER}', os.environ.get('USER', 'unknown'))
        
        config['paths']['experiment_dir'] = str(Path(exp_root) / exp_name)
        
        return config
```

## Updated Config Output

```yaml
# experiment_config.yaml (generated by wizard)

experiment:
  name: coupled_historical_test_001
  description: Testing coupled run
  type: historical

simulation:
  start_year: 1850
  start_month: 1
  start_day: 1
  end_year: 2014

paths:
  experiment_root: /discover/nobackup/username/experiments
  experiment_dir: /discover/nobackup/username/experiments/coupled_historical_test_001
  boundary_conditions: /discover/nobackup/projects/gmao/esm/boundary_conditions
  model_root: /discover/nobackup/projects/gmao/esm/v2.5

components:
  atmosphere: geos_agcm
  ocean: mom6
  ice: cice6

mom6:
  grid:
    choice: 1deg
  # ...
```

## Simplified Standalone Driver

```python
#!/usr/bin/env python3
# link_boundary_conditions.py (workflow-compatible)

import argparse
import logging
import sys
from pathlib import Path
import yaml
import os

from logging_config import setup_logging
from component_manager import ComponentManager
from setup_steps import link_bcs

logger = logging.getLogger('esm_scripting.link_bcs_driver')


def main():
    parser = argparse.ArgumentParser(
        description='Link boundary conditions - Standard workflow task')
    
    # Standard workflow interface
    parser.add_argument('config', type=Path,
                       help='Experiment configuration YAML file')
    
    parser.add_argument('--datetime', type=str,
                       help='Date/time for date-dependent BCs (YYYYMMDD or YYYYMMDDHHMMSS)')
    
    # Workflow control
    parser.add_argument('--component', type=str,
                       help='Link BCs for specific component only')
    
    parser.add_argument('--force', '-f', action='store_true',
                       help='Force overwrite of existing links')
    
    parser.add_argument('--verify', action='store_true',
                       help='Verify BCs after linking')
    
    parser.add_argument('--verbose', '-v', action='store_true',
                       help='Verbose output')
    
    parser.add_argument('--log-file', type=Path,
                       help='Write log to file')
    
    args = parser.parse_args()
    
    # Setup logging
    setup_logging(
        log_level='DEBUG' if args.verbose else 'INFO',
        log_file=args.log_file,
        verbose=args.verbose
    )
    
    logger.info("ESM Boundary Condition Linker")
    
    # Load configuration
    if not args.config.exists():
        logger.error(f"Configuration file not found: {args.config}")
        sys.exit(1)
    
    logger.info(f"Configuration: {args.config}")
    
    with open(args.config) as f:
        config = yaml.safe_load(f)
    
    # Get experiment directory FROM CONFIG (required)
    exp_dir_str = config.get('paths', {}).get('experiment_dir')
    
    if not exp_dir_str:
        logger.error("Configuration missing required field: paths.experiment_dir")
        logger.error("This should have been set by the wizard")
        sys.exit(1)
    
    exp_dir = Path(exp_dir_str)
    logger.info(f"Experiment directory: {exp_dir}")
    
    # Verify experiment exists
    if not exp_dir.exists():
        logger.error(f"Experiment directory does not exist: {exp_dir}")
        logger.error("Run make_experiment.py first")
        sys.exit(1)
    
    # Get or derive datetime
    if args.datetime:
        bc_datetime = args.datetime
        logger.info(f"Using specified datetime: {bc_datetime}")
    else:
        bc_datetime = _get_datetime_from_config(config)
        logger.info(f"Using datetime from config: {bc_datetime}")
    
    # Add runtime info to config
    config['_runtime'] = {
        'datetime': bc_datetime,
        'year': bc_datetime[:4] if bc_datetime else None,
    }
    
    # Get model root FROM CONFIG
    model_root_str = config.get('paths', {}).get('model_root')
    if not model_root_str:
        model_root_str = os.environ.get('MODEL_ROOT')
    
    if not model_root_str:
        logger.error("Cannot determine model_root")
        logger.error("Set paths.model_root in config or MODEL_ROOT environment variable")
        sys.exit(1)
    
    model_root = Path(model_root_str)
    logger.debug(f"Model root: {model_root}")
    
    # Initialize component manager
    registry_path = model_root / 'registry.yaml'
    component_mgr = ComponentManager(str(registry_path), model_root)
    
    # Determine components
    if args.component:
        active_components = [args.component]
    else:
        active_components = component_mgr.get_active_components(config)
    
    logger.info(f"Components: {', '.join(active_components)}")
    
    # Load handlers
    handlers = {}
    for comp_id in active_components:
        handler = component_mgr.load_component_handler(comp_id, config)
        handlers[comp_id] = handler
    
    # Execute BC linking
    try:
        input_dir = exp_dir / "input"
        input_dir.mkdir(exist_ok=True)
        
        logger.info("\n" + "=" * 70)
        logger.info("Linking Boundary Conditions")
        logger.info("=" * 70)
        
        # Global linkbcs
        if not args.component:
            link_bcs._generate_and_run_linkbcs(exp_dir, config)
        
        # Component BCs
        success = 0
        failure = 0
        
        for comp_id, handler in handlers.items():
            try:
                logger.info(f"\nComponent: {comp_id}")
                handler.link_boundary_conditions(input_dir)
                success += 1
            except Exception as e:
                logger.error(f"Failed for {comp_id}: {e}", exc_info=args.verbose)
                failure += 1
        
        logger.info("")
        logger.info(f"Summary: {success} succeeded, {failure} failed")
        
        if failure > 0:
            sys.exit(1)
        
        if args.verify:
            logger.info("\nVerifying...")
            results = link_bcs.verify_boundary_conditions(input_dir, handlers)
            if any(r is False for r in results.values()):
                sys.exit(1)
        
        logger.info("\n✓ Complete")
        
    except Exception as e:
        logger.error(f"Fatal error: {e}", exc_info=True)
        sys.exit(1)


def _get_datetime_from_config(config: Dict[str, Any]) -> str:
    """Get datetime from config simulation section"""
    start_year = config.get('simulation', {}).get('start_year', 2000)
    start_month = config.get('simulation', {}).get('start_month', 1)
    start_day = config.get('simulation', {}).get('start_day', 1)
    
    return f"{start_year:04d}{start_month:02d}{start_day:02d}"


def _show_dry_run_info(exp_dir: Path, handlers: Dict, bc_datetime: str):
    """Show dry run information"""
    logger.info(f"\nWould link to: {exp_dir / 'input'}")
    logger.info(f"Using datetime: {bc_datetime}")
    logger.info("\nComponents:")
    for comp_id in handlers.keys():
        logger.info(f"  • {comp_id}")
    logger.info("\nNo files will be modified.")


if __name__ == '__main__':
    main()
```

## Key Changes

1. **No --experiment-dir argument** - experiment directory comes FROM config
2. **Config contains `paths.experiment_dir`** - wizard outputs this
3. **Standard interface**: `config.yaml` + optional `--datetime`
4. **Everything else derived from config** - model_root, component list, etc.

This matches your workflow engine's interface pattern where tasks primarily consume the YAML config and optionally a datetime.

Does this fit your workflow engine requirements?


**User**
I wonder if the logic in each component for linking bcs is so similar that all that is really needed is just a small dictionary to be generated.  I.e., leave the actual mechanics of making the links to the top level link bcs script.


**ChatGSFC**
Excellent observation! You're right - there's a lot of repeated boilerplate. Let me refactor this:

## Simplified Component Interface

Instead of each component implementing link logic, they just **declare what needs to be linked**:

```python
# component_interface.py (revised)

from abc import ABC, abstractmethod
from typing import Dict, Any, List, Optional
from pathlib import Path

class ComponentConfigHandler(ABC):
    """Base class for component-specific configuration handlers"""
    
    # ... other methods ...
    
    def get_boundary_condition_spec(self) -> Dict[str, Any]:
        """
        Return specification of boundary conditions needed
        
        Returns a declarative dict that the link_bcs script interprets.
        Component doesn't implement linking logic - just declares what's needed.
        
        Returns:
            Dict specifying BC requirements, or None if no BCs needed
        """
        return None  # Default: no BCs
```

## MOM6 Example - Just a Dictionary

```python
# components/ocean/mom6/config_handler.py (simplified)

class MOM6ConfigHandler(ComponentConfigHandler):
    """MOM6 configuration handler"""
    
    def get_boundary_condition_spec(self) -> Dict[str, Any]:
        """
        Declare what boundary conditions MOM6 needs
        
        Returns declarative specification - no linking logic here
        """
        grid_choice = self.get_config('grid.choice')
        
        if not grid_choice:
            return None
        
        if grid_choice == 'custom':
            return {
                'type': 'custom',
                'message': 'Custom grid - provide BCs manually in INPUT/ directory',
                'required_files': [
                    'grid_spec.nc',
                    'ocean_topog.nc',
                    'ocean_hgrid.nc',
                ],
                'target_subdir': 'INPUT',
            }
        
        # Get grid info from catalog
        catalog = self._load_grid_catalog()
        grid_info = catalog['grids'][grid_choice]
        bc_info = grid_info.get('boundary_conditions', {})
        
        # Get BC base path pattern
        bc_base_path = bc_info.get('base_path', f"MOM6/{grid_info['IM']}x{grid_info['JM']}")
        
        # Determine what to link based on run type
        is_coupled = self._is_coupled_run()
        is_cold_start = self.get_global_config('simulation.start_type', 'cold') == 'cold'
        use_tides = self.get_config('physics.use_tides', False)
        
        # Build specification
        spec = {
            'component': 'mom6',
            'source_base': bc_base_path,  # Relative to BC root
            'target_subdir': 'INPUT',     # Create this under input/
            
            'file_groups': []
        }
        
        # Grid files (always needed)
        spec['file_groups'].append({
            'name': 'grid',
            'required': True,
            'files': bc_info.get('grid_files', [
                'grid_spec.nc',
                'ocean_topog.nc',
                'ocean_hgrid.nc',
            ]),
            'source_subdir': None,  # Root of BC directory
        })
        
        # Initial conditions (only for cold start)
        if is_cold_start:
            spec['file_groups'].append({
                'name': 'initial_conditions',
                'required': True,
                'files': bc_info.get('initial_conditions', [
                    'ocean_temp_salt.res.nc',
                    'ocean_velocity.res.nc',
                    'ocean_sbc.res.nc',
                    'MOM.res.nc',
                ]),
                'source_subdir': 'INPUT',  # In INPUT/ subdirectory
            })
        
        # Forcing files (only for uncoupled)
        if not is_coupled:
            spec['file_groups'].append({
                'name': 'forcing',
                'required': True,
                'files': [
                    'taux.nc',
                    'tauy.nc',
                    'q_flux.nc',
                    'swflx.nc',
                    'lw_flux.nc',
                    'precip.nc',
                    'runoff.nc',
                ],
                'source_subdir': 'FORCING',
            })
        
        # Tides (optional, if enabled)
        if use_tides:
            spec['file_groups'].append({
                'name': 'tides',
                'required': False,
                'link_entire_directory': True,
                'source_path': 'tides',  # Absolute path under BC base
                'target_subdir': 'tides',
            })
        
        # SST validation data (optional, for coupled runs)
        if is_coupled:
            spec['file_groups'].append({
                'name': 'sst_validation',
                'required': False,
                'link_entire_directory': True,
                'source_path': f"SST/MERRA2/{grid_info['IM']}x{grid_info['JM']}/v1",
                'target_subdir': 'sst_data',
            })
        
        return spec
```

## Generic BC Linker (Does All the Work)

```python
# setup_steps/link_bcs.py (revised with generic linker)

import logging
from pathlib import Path
from typing import Dict, Any, Optional, List

logger = logging.getLogger('esm_scripting.link_bcs')


def link_all_boundary_conditions(exp_dir: Path, 
                                 config: Dict[str, Any],
                                 component_handlers: Dict) -> None:
    """
    Link boundary conditions for all active components
    
    Generic implementation - components provide specs, this does the linking
    """
    logger.info("=" * 70)
    logger.info("Step 6: Linking Boundary Conditions")
    logger.info("=" * 70)
    
    input_dir = exp_dir / "input"
    input_dir.mkdir(exist_ok=True)
    
    # Get BC base from config
    bc_base = _get_bc_base_from_config(config)
    logger.debug(f"BC base: {bc_base}")
    
    # Generate and run linkbcs script (for GEOS shared BCs)
    try:
        _generate_and_run_linkbcs(exp_dir, config)
    except Exception as e:
        logger.error(f"linkbcs script failed: {e}")
        logger.warning("Continuing with component BCs...")
    
    # Process each component
    success_count = 0
    failure_count = 0
    
    for comp_id, handler in component_handlers.items():
        logger.info(f"\nComponent: {comp_id}")
        
        try:
            # Get BC specification from component
            bc_spec = handler.get_boundary_condition_spec()
            
            if bc_spec is None:
                logger.info(f"  No boundary conditions needed")
                success_count += 1
                continue
            
            # Handle custom/manual BC setup
            if bc_spec.get('type') == 'custom':
                _handle_custom_bc_spec(input_dir, bc_spec)
                success_count += 1
                continue
            
            # Use generic linker to process the spec
            stats = _link_from_spec(bc_base, input_dir, bc_spec, config)
            
            # Report
            total_linked = sum(stats.values())
            logger.info(f"  ✓ Linked {total_linked} files")
            
            for group_name, count in stats.items():
                if count > 0:
                    logger.info(f"    • {group_name}: {count} files")
            
            success_count += 1
            
        except Exception as e:
            logger.error(f"  ✗ Failed to link BCs for {comp_id}: {e}", exc_info=True)
            failure_count += 1
    
    # Summary
    logger.info("")
    logger.info(f"BC linking summary: {success_count} succeeded, {failure_count} failed")
    
    if failure_count > 0:
        logger.warning("Some boundary conditions could not be linked")
    else:
        logger.info("✓ All boundary conditions linked successfully")


def _link_from_spec(bc_base: Path, 
                    input_dir: Path,
                    bc_spec: Dict[str, Any],
                    config: Dict[str, Any]) -> Dict[str, int]:
    """
    Generic BC linker - interprets component BC specification
    
    This is the ONLY place that actually creates symlinks/copies files.
    Components just provide specs, this does the work.
    
    Args:
        bc_base: Base directory for boundary conditions
        input_dir: Target input directory
        bc_spec: BC specification from component
        config: Full configuration (for variable expansion)
    
    Returns:
        Dict of group_name -> count of files linked
    """
    component_name = bc_spec.get('component', 'unknown')
    source_base = bc_spec.get('source_base')
    target_subdir = bc_spec.get('target_subdir', component_name)
    
    logger.debug(f"Processing BC spec for {component_name}")
    logger.debug(f"  Source base: {source_base}")
    logger.debug(f"  Target subdir: {target_subdir}")
    
    # Determine full source path
    source_dir = bc_base / source_base
    
    if not source_dir.exists():
        logger.error(f"  BC source directory not found: {source_dir}")
        _log_bc_alternatives(bc_base, source_base, component_name)
        raise FileNotFoundError(f"BC directory not found: {source_dir}")
    
    logger.info(f"  Source: {source_dir}")
    
    # Create target directory
    target_dir = input_dir / target_subdir
    target_dir.mkdir(exist_ok=True, parents=True)
    logger.debug(f"  Target: {target_dir}")
    
    # Process each file group
    stats = {}
    
    for group in bc_spec.get('file_groups', []):
        group_name = group.get('name', 'unknown')
        logger.debug(f"  Processing group: {group_name}")
        
        # Check if this group is entire directory link
        if group.get('link_entire_directory', False):
            count = _link_directory(
                bc_base,
                target_dir,
                group,
                config
            )
            stats[group_name] = count
        else:
            # Link individual files
            count = _link_file_group(
                source_dir,
                target_dir,
                group,
                config
            )
            stats[group_name] = count
        
        # Check if required group had no files
        if group.get('required', False) and count == 0:
            logger.warning(f"  ⚠ Required group '{group_name}' linked 0 files")
    
    return stats


def _link_file_group(source_dir: Path,
                     target_dir: Path,
                     group: Dict[str, Any],
                     config: Dict[str, Any]) -> int:
    """
    Link a group of individual files
    
    Args:
        source_dir: Base source directory
        target_dir: Target directory
        group: File group specification
        config: Full config (for variable expansion)
    
    Returns:
        Number of files linked
    """
    files = group.get('files', [])
    source_subdir = group.get('source_subdir')
    group_name = group.get('name', 'unknown')
    
    # Determine source directory for this group
    if source_subdir:
        group_source_dir = source_dir / source_subdir
    else:
        group_source_dir = source_dir
    
    logger.debug(f"    Group source: {group_source_dir}")
    
    linked_count = 0
    
    for filename in files:
        # Expand variables in filename if needed
        expanded_filename = _expand_variables(filename, config)
        
        source_file = group_source_dir / expanded_filename
        target_file = target_dir / expanded_filename
        
        if source_file.exists():
            # Create parent dirs if needed
            target_file.parent.mkdir(parents=True, exist_ok=True)
            
            # Remove existing link/file
            if target_file.exists() or target_file.is_symlink():
                target_file.unlink()
            
            # Create symlink
            target_file.symlink_to(source_file)
            linked_count += 1
            logger.debug(f"      Linked: {expanded_filename}")
        else:
            # Try alternate locations if specified
            alternate_found = False
            
            for alt_subdir in group.get('alternate_locations', []):
                alt_source = source_dir / alt_subdir / expanded_filename
                if alt_source.exists():
                    target_file.parent.mkdir(parents=True, exist_ok=True)
                    if target_file.exists() or target_file.is_symlink():
                        target_file.unlink()
                    target_file.symlink_to(alt_source)
                    linked_count += 1
                    logger.debug(f"      Linked: {expanded_filename} (from {alt_subdir}/)")
                    alternate_found = True
                    break
            
            if not alternate_found:
                if group.get('required', False):
                    logger.warning(f"      Required file not found: {expanded_filename}")
                else:
                    logger.debug(f"      Optional file not found: {expanded_filename}")
    
    return linked_count


def _link_directory(bc_base: Path,
                    target_parent: Path,
                    group: Dict[str, Any],
                    config: Dict[str, Any]) -> int:
    """
    Link an entire directory
    
    Args:
        bc_base: BC base directory
        target_parent: Parent directory for target link
        group: Directory group specification
        config: Full config
    
    Returns:
        Number of files in linked directory (approximate)
    """
    source_path_spec = group.get('source_path')
    target_subdir = group.get('target_subdir', 'data')
    group_name = group.get('name', 'unknown')
    
    # Expand variables
    source_path = _expand_variables(source_path_spec, config)
    
    # Determine full source path
    if Path(source_path).is_absolute():
        source_dir = Path(source_path)
    else:
        source_dir = bc_base / source_path
    
    logger.debug(f"    Linking directory: {source_dir}")
    
    if not source_dir.exists():
        if group.get('required', False):
            logger.warning(f"      Required directory not found: {source_dir}")
        else:
            logger.debug(f"      Optional directory not found: {source_dir}")
        return 0
    
    # Create target link
    target_link = target_parent / target_subdir
    
    # Remove existing
    if target_link.exists() or target_link.is_symlink():
        if target_link.is_symlink():
            target_link.unlink()
        else:
            import shutil
            shutil.rmtree(target_link)
    
    # Create symlink to entire directory
    target_link.symlink_to(source_dir)
    
    # Count files (approximate)
    file_count = len(list(source_dir.glob("*")))
    logger.debug(f"      Linked directory with ~{file_count} files")
    
    return file_count


def _expand_variables(template: str, config: Dict[str, Any]) -> str:
    """
    Expand variables in template string
    
    Supports:
    - ${simulation.start_year}
    - ${mom6.grid.im}
    - Environment variables: ${USER}
    
    Args:
        template: String with ${variable} placeholders
        config: Configuration dict
    
    Returns:
        Expanded string
    """
    if not isinstance(template, str):
        return template
    
    if '${' not in template:
        return template
    
    import re
    from string import Template
    
    # Build substitution context
    context = {}
    
    # Flatten config for easy access
    def flatten(d, prefix=''):
        for key, value in d.items():
            if key.startswith('_'):
                continue  # Skip metadata sections
            
            new_key = f"{prefix}.{key}" if prefix else key
            
            if isinstance(value, dict):
                flatten(value, new_key)
            else:
                context[new_key] = value
    
    flatten(config)
    
    # Add environment variables
    import os
    context['USER'] = os.environ.get('USER', 'unknown')
    context['HOME'] = os.environ.get('HOME', '')
    
    # Substitute
    try:
        result = Template(template).safe_substitute(context)
        return result
    except Exception as e:
        logger.warning(f"Could not expand template '{template}': {e}")
        return template


def _handle_custom_bc_spec(input_dir: Path, bc_spec: Dict[str, Any]) -> None:
    """
    Handle custom BC specification
    
    Creates directories and README for manual BC setup
    """
    message = bc_spec.get('message', 'Custom BC setup required')
    logger.warning(message)
    
    target_subdir = bc_spec.get('target_subdir', 'INPUT')
    target_dir = input_dir / target_subdir
    target_dir.mkdir(exist_ok=True, parents=True)
    
    required_files = bc_spec.get('required_files', [])
    
    logger.info(f"  Place files in: {target_dir}")
    logger.info("  Required files:")
    for filename in required_files:
        logger.info(f"    - {filename}")
    
    # Create README
    readme = target_dir / "README_CUSTOM_BC.txt"
    with open(readme, 'w') as f:
        f.write("Custom Boundary Conditions Required\n")
        f.write("=" * 60 + "\n\n")
        f.write(f"{message}\n\n")
        f.write("Required files:\n")
        for filename in required_files:
            f.write(f"  - {filename}\n")
    
    logger.info(f"  Created: {readme}")


def _get_bc_base_from_config(config: Dict[str, Any]) -> Path:
    """Get BC base directory from config"""
    
    # Try explicit path
    bc_base = config.get('paths', {}).get('boundary_conditions')
    if bc_base:
        return Path(bc_base)
    
    # Site-specific defaults
    site = config.get('system', {}).get('site', 'NCCS')
    
    site_defaults = {
        'NCCS': '/discover/nobackup/projects/gmao/ssd/aogcm/ocean_bcs',
        'NAS': '/nobackup/gmao_SIteam/ModelData/bcs_shared/make_bcs_inputs/ocean',
    }
    
    bc_base_str = site_defaults.get(site, site_defaults['NCCS'])
    return Path(bc_base_str)


def _log_bc_alternatives(bc_base: Path, requested_path: str, component: str) -> None:
    """Log alternative BC locations if requested path not found"""
    
    logger.info("  Possible solutions:")
    logger.info("    1. Check paths.boundary_conditions in your config")
    logger.info("    2. Verify BC files exist on this system")
    logger.info("    3. Generate BCs using make_bcs tools")
    
    # Try to find similar directories
    parent = bc_base / component.upper()
    if parent.exists():
        available = [d.name for d in parent.iterdir() if d.is_dir()]
        if available:
            logger.info(f"    4. Available {component} grids: {', '.join(available[:5])}")
```

## Other Component Examples

### CICE6 - Simple Spec

```python
# components/ice/cice6/config_handler.py

class CICE6ConfigHandler(ComponentConfigHandler):
    
    def get_boundary_condition_spec(self) -> Dict[str, Any]:
        """CICE6 BC specification"""
        
        # CICE6 grid matches ocean grid
        ocean_grid = self.get_global_config('mom6.grid.choice')
        if not ocean_grid:
            return None
        
        # Get ocean dimensions
        mom6_im = self.get_global_config('mom6.grid.im')
        mom6_jm = self.get_global_config('mom6.grid.jm')
        
        return {
            'component': 'cice6',
            'source_base': f"CICE6/{mom6_im}x{mom6_jm}",
            'target_subdir': 'INPUT',  # Shares INPUT with MOM6
            
            'file_groups': [
                {
                    'name': 'grid',
                    'required': True,
                    'files': [
                        'cice_grid.nc',
                        'cice_kmt.nc',
                    ],
                },
                {
                    'name': 'initial_conditions',
                    'required': True,
                    'files': ['cice_ic.nc'],
                    'note': 'Only for cold start',
                },
            ]
        }
```

### Data Ocean - Different Pattern

```python
# components/ocean/data_ocean/config_handler.py

class DataOceanConfigHandler(ComponentConfigHandler):
    
    def get_boundary_condition_spec(self) -> Dict[str, Any]:
        """Data ocean BC specification"""
        
        dataset = self.get_config('dataset', 'reynolds_oi')
        resolution = self.get_config('resolution', 'o2')
        
        # Map resolution to IM x JM
        res_map = {
            'o1': (360, 180),
            'o2': (1440, 720),
            'o3': (2880, 1440),
        }
        
        im, jm = res_map.get(resolution, (1440, 720))
        
        # Map dataset to file patterns
        dataset_info = {
            'reynolds_oi': {
                'sst_file': f'dataoceanfile_MERRA_sst_1971-current.{im}x{jm}.LE',
                'ice_file': f'dataoceanfile_MERRA_fraci_1971-current.{im}x{jm}.LE',
            },
            'merra2': {
                'sst_file': f'dataoceanfile_MERRA2_SST.{im}x{jm}.${{simulation.start_year}}.data',
                'ice_file': f'dataoceanfile_MERRA2_ICE.{im}x{jm}.${{simulation.start_year}}.data',
            },
        }
        
        files_info = dataset_info.get(dataset, dataset_info['merra2'])
        
        return {
            'component': 'data_ocean',
            'source_base': f"SST/{dataset.upper()}/{im}x{jm}",
            'target_subdir': 'sst_data',
            
            'file_groups': [
                {
                    'name': 'sst',
                    'required': True,
                    'files': [files_info['sst_file']],
                },
                {
                    'name': 'ice',
                    'required': True,
                    'files': [files_info['ice_file']],
                },
                {
                    'name': 'kpar',
                    'required': False,
                    'files': [f'SEAWIFS_KPAR_mon_clim.{im}x{jm}'],
                },
            ]
        }
```

### GEOS Atmosphere - Can Also Use This Pattern

```python
# components/atmosphere/geos/config_handler.py

class GEOSConfigHandler(ComponentConfigHandler):
    
    def get_boundary_condition_spec(self) -> Dict[str, Any]:
        """GEOS atmosphere BC specification"""
        
        resolution = self.get_config('resolution', 'C96')
        lsm_version = self.get_config('land_surface.version', 'NL3')
        
        return {
            'component': 'geos_agcm',
            'source_base': f"{lsm_version}/{resolution}",
            'target_subdir': 'atmosphere',
            
            'file_groups': [
                {
                    'name': 'tiles',
                    'required': True,
                    'link_entire_directory': True,
                    'source_path': f"{lsm_version}/{resolution}",
                    'target_subdir': 'tiles',
                },
                {
                    'name': 'chemistry',
                    'required': True,
                    'link_entire_directory': True,
                    'source_path': 'chemistry',
                    'target_subdir': 'chemistry',
                },
            ]
        }
```

## Benefits

✅ **DRY (Don't Repeat Yourself)** - Link logic in one place  
✅ **Declarative** - Components just specify what they need  
✅ **Consistent** - All BCs linked the same way  
✅ **Maintainable** - Fix linking bugs in one place  
✅ **Testable** - Generic linker can be unit tested  
✅ **Extensible** - Add new file group types easily  
✅ **Simpler components** - Less code per component  

The components become much simpler - they just return a dictionary specification, and the generic linker does all the work!


**User**
That left a lot of hardwired information in tho component spec file.   Isn't that what defaults/catalogs are for?


**ChatGSFC**
You're absolutely right! Let me refactor to push that hardcoded information into the catalogs:

## Move Hardcoded Info to Catalogs

```yaml
# components/ocean/mom6/mom6_grid_catalog.yaml (enhanced)

grids:
  1deg:
    name: "1 degree Mercator"
    description: "Standard resolution for climate modeling"
    
    # Grid dimensions
    NX: 360
    NY: 200
    NK: 50
    IM: 360
    JM: 200
    NIGLOBAL: 360
    NJGLOBAL: 200
    NX_HALO: 4
    NY_HALO: 4
    
    # MPI layout
    layout: [18, 10]
    
    # Timestep
    DT_OCEAN: 3600
    
    # Resource estimates
    total_cores: 180
    memory_estimate_gb: 28.8
    
    # Boundary condition specification
    boundary_conditions:
      source_base: "MOM6/360x200"
      target_subdir: "INPUT"
      
      file_groups:
        - name: grid
          required: true
          files:
            - grid_spec.nc
            - ocean_topog.nc
            - ocean_hgrid.nc
          alternate_locations:
            - INPUT
        
        - name: initial_conditions
          required: true
          condition: cold_start  # Only if cold start
          files:
            - ocean_temp_salt.res.nc
            - ocean_velocity.res.nc
            - ocean_sbc.res.nc
            - MOM.res.nc
          source_subdir: INPUT
        
        - name: forcing
          required: true
          condition: uncoupled  # Only if not coupled
          files:
            - taux.nc
            - tauy.nc
            - q_flux.nc
            - swflx.nc
            - lw_flux.nc
            - precip.nc
            - runoff.nc
          source_subdir: FORCING
        
        - name: tides
          required: false
          condition: use_tides  # Only if tides enabled
          link_entire_directory: true
          source_path: tides  # Relative to BC base root
          target_subdir: tides
        
        - name: sst_validation
          required: false
          condition: coupled  # Optional validation data
          link_entire_directory: true
          source_path: "SST/MERRA2/360x200/v1"
          target_subdir: sst_data
  
  025deg:
    name: "1/4 degree tripolar"
    NX: 36
    NY: 30
    IM: 1440
    JM: 1080
    # ... grid params ...
    
    boundary_conditions:
      source_base: "MOM6/1440x1080"
      target_subdir: "INPUT"
      
      file_groups:
        - name: grid
          required: true
          files:
            - grid_spec.nc
            - ocean_topog.nc
            - ocean_hgrid.nc
        # ... same structure as 1deg
```

## Simplified Component Handler

```python
# components/ocean/mom6/config_handler.py (much simpler!)

class MOM6ConfigHandler(ComponentConfigHandler):
    """MOM6 configuration handler"""
    
    def get_boundary_condition_spec(self) -> Dict[str, Any]:
        """
        Get MOM6 BC specification from catalog
        
        All the details are in the catalog - this just retrieves and
        evaluates conditions.
        """
        grid_choice = self.get_config('grid.choice')
        
        if not grid_choice:
            return None
        
        if grid_choice == 'custom':
            # Custom grid - use default custom spec from catalog or defaults
            return self._get_custom_bc_spec()
        
        # Load grid catalog
        catalog = self._load_grid_catalog()
        
        if grid_choice not in catalog['grids']:
            logger.error(f"Unknown grid: {grid_choice}")
            return None
        
        grid_info = catalog['grids'][grid_choice]
        
        # Get BC spec from catalog
        bc_spec = grid_info.get('boundary_conditions', {})
        
        if not bc_spec:
            logger.warning(f"No BC specification in catalog for {grid_choice}")
            return None
        
        # Evaluate conditions and filter file groups
        filtered_spec = self._evaluate_conditions(bc_spec)
        
        return filtered_spec
    
    def _evaluate_conditions(self, bc_spec: Dict[str, Any]) -> Dict[str, Any]:
        """
        Evaluate conditional file groups
        
        Filters file_groups based on conditions like:
        - condition: cold_start
        - condition: coupled
        - condition: use_tides
        """
        spec = bc_spec.copy()
        
        # Determine conditions
        conditions = {
            'cold_start': self.get_global_config('simulation.start_type', 'cold') == 'cold',
            'warm_start': self.get_global_config('simulation.start_type', 'cold') != 'cold',
            'coupled': self._is_coupled_run(),
            'uncoupled': not self._is_coupled_run(),
            'use_tides': self.get_config('physics.use_tides', False),
        }
        
        logger.debug(f"BC conditions: {conditions}")
        
        # Filter file groups based on conditions
        filtered_groups = []
        
        for group in spec.get('file_groups', []):
            condition = group.get('condition')
            
            if condition is None:
                # No condition - always include
                filtered_groups.append(group)
            elif condition in conditions and conditions[condition]:
                # Condition is met - include
                filtered_groups.append(group)
                logger.debug(f"  Including group '{group['name']}' (condition: {condition})")
            else:
                # Condition not met - skip
                logger.debug(f"  Skipping group '{group['name']}' (condition: {condition} = False)")
        
        spec['file_groups'] = filtered_groups
        
        return spec
    
    def _get_custom_bc_spec(self) -> Dict[str, Any]:
        """
        Get BC spec for custom grid
        
        Could come from a catalog entry for custom grids
        """
        # Load custom grid BC spec from defaults
        custom_spec_file = self.component_dir / "custom_grid_bc_spec.yaml"
        
        if custom_spec_file.exists():
            with open(custom_spec_file) as f:
                return yaml.safe_load(f)
        
        # Fallback
        return {
            'type': 'custom',
            'message': 'Custom grid - provide BCs manually in INPUT/ directory',
            'required_files': [
                'grid_spec.nc',
                'ocean_topog.nc',
                'ocean_hgrid.nc',
            ],
            'target_subdir': 'INPUT',
        }
    
    def _is_coupled_run(self) -> bool:
        """Check if coupled atmosphere-ocean run"""
        components = self.get_global_config('components', {})
        atmosphere = components.get('atmosphere')
        return atmosphere is not None and atmosphere != 'none'
```

## Even Simpler - Default BC Spec File

```yaml
# components/ocean/mom6/default_bc_spec.yaml
# Default BC specification for MOM6 (applies to all grids unless overridden)

component: mom6
target_subdir: INPUT

# Default file groups (can be overridden in grid catalog)
file_groups:
  - name: grid
    required: true
    files:
      - grid_spec.nc
      - ocean_topog.nc
      - ocean_hgrid.nc
    alternate_locations:
      - INPUT
  
  - name: initial_conditions
    required: true
    condition: cold_start
    files:
      - ocean_temp_salt.res.nc
      - ocean_velocity.res.nc
      - ocean_sbc.res.nc
      - MOM.res.nc
    source_subdir: INPUT
  
  - name: forcing
    required: true
    condition: uncoupled
    files:
      - taux.nc
      - tauy.nc
      - q_flux.nc
      - swflx.nc
      - lw_flux.nc
      - precip.nc
      - runoff.nc
    source_subdir: FORCING
  
  - name: tides
    required: false
    condition: use_tides
    link_entire_directory: true
    source_path: tides
    target_subdir: tides
  
  - name: sst_validation
    required: false
    condition: coupled
    link_entire_directory: true
    source_path: "SST/MERRA2/${mom6.grid.im}x${mom6.grid.jm}/v1"
    target_subdir: sst_data
```

## Minimal Component Handler

```python
# components/ocean/mom6/config_handler.py (minimal!)

class MOM6ConfigHandler(ComponentConfigHandler):
    """MOM6 configuration handler"""
    
    def get_boundary_condition_spec(self) -> Dict[str, Any]:
        """
        Get MOM6 BC specification
        
        Loads from:
        1. Grid catalog (grid-specific overrides)
        2. Default BC spec (common to all MOM6 grids)
        """
        grid_choice = self.get_config('grid.choice')
        
        if not grid_choice:
            return None
        
        # Load default BC spec
        default_spec = self._load_default_bc_spec()
        
        if grid_choice == 'custom':
            # For custom, use the default spec as-is (or a custom variant)
            return default_spec
        
        # Load grid catalog
        catalog = self._load_grid_catalog()
        grid_info = catalog['grids'][grid_choice]
        
        # Get BC spec - either from catalog or use default
        if 'boundary_conditions' in grid_info:
            # Grid has specific BC info in catalog
            bc_spec = grid_info['boundary_conditions']
            
            # Merge with defaults (catalog overrides defaults)
            bc_spec = self._merge_bc_specs(default_spec, bc_spec)
        else:
            # Use default spec, just set source_base
            bc_spec = default_spec.copy()
            bc_spec['source_base'] = f"MOM6/{grid_info['IM']}x{grid_info['JM']}"
        
        # Evaluate conditions
        bc_spec = self._evaluate_conditions(bc_spec)
        
        return bc_spec
    
    def _load_default_bc_spec(self) -> Dict[str, Any]:
        """Load default BC specification for MOM6"""
        spec_file = self.component_dir / "default_bc_spec.yaml"
        
        with open(spec_file) as f:
            return yaml.safe_load(f)
    
    def _merge_bc_specs(self, default_spec: Dict, catalog_spec: Dict) -> Dict:
        """
        Merge catalog BC spec with defaults
        
        Catalog can override defaults or add new file groups
        """
        import copy
        merged = copy.deepcopy(default_spec)
        
        # Override top-level keys
        for key in ['source_base', 'target_subdir']:
            if key in catalog_spec:
                merged[key] = catalog_spec[key]
        
        # Merge or override file_groups
        if 'file_groups' in catalog_spec:
            # Catalog can completely replace or extend
            if catalog_spec.get('replace_file_groups', False):
                merged['file_groups'] = catalog_spec['file_groups']
            else:
                # Extend defaults with catalog groups
                merged['file_groups'].extend(catalog_spec['file_groups'])
        
        return merged
    
    def _evaluate_conditions(self, bc_spec: Dict[str, Any]) -> Dict[str, Any]:
        """
        Evaluate conditional file groups
        
        This is the ONLY component-specific logic needed!
        """
        spec = bc_spec.copy()
        
        # Evaluate conditions based on THIS component's config
        conditions = {
            'cold_start': self.get_global_config('simulation.start_type', 'cold') == 'cold',
            'warm_start': self.get_global_config('simulation.start_type', 'cold') != 'cold',
            'coupled': self._is_coupled_run(),
            'uncoupled': not self._is_coupled_run(),
            'use_tides': self.get_config('physics.use_tides', False),
        }
        
        # Filter file groups
        filtered_groups = [
            group for group in spec.get('file_groups', [])
            if self._should_include_group(group, conditions)
        ]
        
        spec['file_groups'] = filtered_groups
        
        return spec
    
    def _should_include_group(self, group: Dict, conditions: Dict[str, bool]) -> bool:
        """Check if a file group should be included based on conditions"""
        condition = group.get('condition')
        
        if condition is None:
            return True  # No condition - always include
        
        return conditions.get(condition, False)
    
    def _is_coupled_run(self) -> bool:
        """Check if coupled run"""
        components = self.get_global_config('components', {})
        return components.get('atmosphere') not in [None, 'none']
```

## CICE6 - Even Simpler

```yaml
# components/ice/cice6/default_bc_spec.yaml

component: cice6
source_base: "CICE6/${mom6.grid.im}x${mom6.grid.jm}"  # References other component
target_subdir: INPUT

file_groups:
  - name: grid
    required: true
    files:
      - cice_grid.nc
      - cice_kmt.nc
  
  - name: initial_conditions
    required: true
    condition: cold_start
    files:
      - cice_ic.nc
```

```python
# components/ice/cice6/config_handler.py (trivial!)

class CICE6ConfigHandler(ComponentConfigHandler):
    """CICE6 configuration handler"""
    
    def get_boundary_condition_spec(self) -> Dict[str, Any]:
        """Get CICE6 BC spec - just loads from file"""
        
        # Load default spec
        spec_file = self.component_dir / "default_bc_spec.yaml"
        with open(spec_file) as f:
            bc_spec = yaml.safe_load(f)
        
        # Evaluate conditions
        conditions = {
            'cold_start': self.get_global_config('simulation.start_type', 'cold') == 'cold',
        }
        
        # Filter groups
        bc_spec['file_groups'] = [
            g for g in bc_spec['file_groups']
            if not g.get('condition') or conditions.get(g['condition'], False)
        ]
        
        return bc_spec
```

## Data Ocean - All in Catalog

```yaml
# components/ocean/data_ocean/data_ocean_catalog.yaml

datasets:
  reynolds_oi:
    name: "Reynolds Optimum Interpolation SST"
    description: "Weekly SST, 1981-present"
    temporal_resolution: weekly
    
    resolutions:
      o1:
        im: 360
        jm: 180
        boundary_conditions:
          source_base: "SST/REYNOLDS_OI/360x180"
          target_subdir: sst_data
          file_groups:
            - name: sst
              required: true
              files:
                - dataoceanfile_REYNOLDS_sst.360x180.data
            - name: ice
              required: true
              files:
                - dataoceanfile_REYNOLDS_ice.360x180.data
      
      o2:
        im: 1440
        jm: 720
        boundary_conditions:
          source_base: "SST/REYNOLDS_OI/1440x720"
          target_subdir: sst_data
          file_groups:
            - name: sst
              required: true
              files:
                - dataoceanfile_REYNOLDS_sst.1440x720.data
            - name: ice
              required: true
              files:
                - dataoceanfile_REYNOLDS_ice.1440x720.data
  
  merra2:
    name: "MERRA-2 SST"
    description: "High quality reanalysis SST"
    temporal_resolution: hourly
    
    resolutions:
      o2:
        im: 1440
        jm: 720
        boundary_conditions:
          source_base: "SST/MERRA2/1440x720"
          target_subdir: sst_data
          file_groups:
            - name: sst
              required: true
              files:
                - "dataoceanfile_MERRA2_SST.1440x720.${simulation.start_year}.data"
            - name: ice
              required: true
              files:
                - "dataoceanfile_MERRA2_ICE.1440x720.${simulation.start_year}.data"
            - name: kpar
              required: false
              files:
                - SEAWIFS_KPAR_mon_clim.1440x720
```

```python
# components/ocean/data_ocean/config_handler.py (trivial!)

class DataOceanConfigHandler(ComponentConfigHandler):
    """Data ocean configuration handler"""
    
    def get_boundary_condition_spec(self) -> Dict[str, Any]:
        """Get data ocean BC spec from catalog"""
        
        dataset = self.get_config('dataset', 'merra2')
        resolution = self.get_config('resolution', 'o2')
        
        # Load catalog
        catalog = self._load_catalog()
        
        if dataset not in catalog['datasets']:
            logger.error(f"Unknown dataset: {dataset}")
            return None
        
        dataset_info = catalog['datasets'][dataset]
        
        if resolution not in dataset_info['resolutions']:
            logger.error(f"Dataset {dataset} not available at resolution {resolution}")
            return None
        
        # Get BC spec - it's all in the catalog!
        bc_spec = dataset_info['resolutions'][resolution]['boundary_conditions']
        
        return bc_spec
    
    def _load_catalog(self) -> Dict:
        """Load data ocean catalog"""
        catalog_file = self.component_dir / "data_ocean_catalog.yaml"
        with open(catalog_file) as f:
            return yaml.safe_load(f)
```

## Generic Condition Evaluator

For components that need it, provide a helper:

```python
# component_interface.py (add helper method)

class ComponentConfigHandler(ABC):
    """Base class for component handlers"""
    
    # ... existing methods ...
    
    def evaluate_bc_conditions(self, bc_spec: Dict[str, Any]) -> Dict[str, Any]:
        """
        Generic condition evaluator
        
        Components can override to add custom conditions,
        or use this default implementation.
        
        Default conditions:
        - cold_start / warm_start
        - coupled / uncoupled
        - Component-specific config values (e.g., use_tides)
        """
        spec = bc_spec.copy()
        
        # Build condition context
        conditions = self._build_condition_context()
        
        # Filter file groups
        filtered_groups = []
        for group in spec.get('file_groups', []):
            if self._evaluate_group_condition(group, conditions):
                filtered_groups.append(group)
        
        spec['file_groups'] = filtered_groups
        
        return spec
    
    def _build_condition_context(self) -> Dict[str, bool]:
        """
        Build condition evaluation context
        
        Subclasses can override to add component-specific conditions
        """
        # Standard conditions available to all components
        conditions = {
            'cold_start': self.get_global_config('simulation.start_type', 'cold') == 'cold',
            'warm_start': self.get_global_config('simulation.start_type', 'cold') != 'cold',
        }
        
        # Check if coupled (any atmosphere component)
        components = self.get_global_config('components', {})
        has_atmosphere = components.get('atmosphere') not in [None, 'none']
        conditions['coupled'] = has_atmosphere
        conditions['uncoupled'] = not has_atmosphere
        
        # Add all component config boolean values as conditions
        for key, value in self._flatten_config(self.config).items():
            if isinstance(value, bool):
                conditions[key] = value
        
        return conditions
    
    def _evaluate_group_condition(self, group: Dict, conditions: Dict[str, bool]) -> bool:
        """Evaluate if a file group should be included"""
        condition = group.get('condition')
        
        if condition is None:
            return True  # No condition - always include
        
        # Evaluate condition
        return conditions.get(condition, False)
    
    def _flatten_config(self, config: Dict, prefix: str = '') -> Dict[str, Any]:
        """Flatten nested config to dot notation"""
        flat = {}
        for key, value in config.items():
            full_key = f"{prefix}.{key}" if prefix else key
            if isinstance(value, dict):
                flat.update(self._flatten_config(value, full_key))
            else:
                flat[full_key] = value
        return flat
```

## Ultra-Minimal Component Handler

With all this infrastructure, component handlers become trivial:

```python
# components/ocean/mom6/config_handler.py (ultra-minimal)

class MOM6ConfigHandler(ComponentConfigHandler):
    """MOM6 configuration handler"""
    
    def get_boundary_condition_spec(self) -> Dict[str, Any]:
        """Get BC spec - everything is in catalogs/defaults"""
        
        grid_choice = self.get_config('grid.choice')
        if not grid_choice:
            return None
        
        # Load grid catalog
        catalog = self._load_grid_catalog()
        
        if grid_choice == 'custom':
            # Load custom spec
            return self._load_bc_spec('custom_grid_bc_spec.yaml')
        
        if grid_choice not in catalog['grids']:
            return None
        
        grid_info = catalog['grids'][grid_choice]
        
        # BC spec is in catalog
        bc_spec = grid_info.get('boundary_conditions')
        
        if not bc_spec:
            # Fall back to default spec with computed source_base
            bc_spec = self._load_bc_spec('default_bc_spec.yaml')
            bc_spec['source_base'] = f"MOM6/{grid_info['IM']}x{grid_info['JM']}"
        
        # Evaluate conditions (generic method from base class)
        return self.evaluate_bc_conditions(bc_spec)
    
    def _load_bc_spec(self, filename: str) -> Dict[str, Any]:
        """Load BC spec file"""
        spec_file = self.component_dir / filename
        with open(spec_file) as f:
            return yaml.safe_load(f)
```

## Summary

Now the information lives in the right places:

| Information | Location | Maintained By |
|-------------|----------|---------------|
| File lists | `default_bc_spec.yaml` | Component experts |
| Grid-specific paths | `grid_catalog.yaml` | Component experts |
| Condition logic | Base class helper | Framework |
| Linking mechanics | `link_bcs.py` | Framework |
| Component handler | Minimal glue code | Component experts |

**Component handlers are now ~20 lines** instead of ~200 lines, and all the BC knowledge is in catalogs where it belongs!

Does this achieve the level of simplification you were looking for?


**User**
Please show the latest implementation of the base ComponentConfigHandler


**ChatGSFC**
Here's the complete, up-to-date base `ComponentConfigHandler`:

```python
# component_interface.py
"""
Standard interface for model component configuration handlers

All components (MOM6, GEOS, CICE6, etc.) implement this interface.
"""

from abc import ABC, abstractmethod
from typing import Dict, Any, List, Optional
from pathlib import Path
import yaml
import logging

logger = logging.getLogger('esm_scripting.component_interface')


class ComponentConfigHandler(ABC):
    """
    Base class for component-specific configuration handlers
    
    Each component (MOM6, GEOS, CICE, etc.) provides a subclass
    that knows how to:
    - Validate its configuration
    - Generate its config files
    - Compute resource requirements
    - Specify boundary conditions to link
    """
    
    def __init__(self, component_id: str, config: Dict[str, Any], 
                 model_root: Path):
        """
        Initialize component handler
        
        Args:
            component_id: Component identifier (e.g., 'mom6', 'cice6')
            config: FULL experiment configuration (hierarchical)
            model_root: Path to model installation
        """
        self.component_id = component_id
        self.full_config = config
        
        # Extract this component's config section
        self.config = config.get(component_id, {})
        
        # Access to other config sections
        self.experiment_config = config.get('experiment', {})
        self.simulation_config = config.get('simulation', {})
        self.components_config = config.get('components', {})
        
        self.model_root = model_root
        self.component_dir = model_root / "components" / self._get_component_path()
        
        logger.debug(f"Initialized {component_id} handler")
        logger.debug(f"  Component dir: {self.component_dir}")
    
    @abstractmethod
    def _get_component_path(self) -> str:
        """
        Return the relative path to component directory
        
        Example: "ocean/mom6" or "atmosphere/geos"
        """
        pass
    
    # =====================================================================
    # Configuration Access Helpers
    # =====================================================================
    
    def get_config(self, key_path: str, default: Any = None, 
                   required: bool = False) -> Any:
        """
        Get a configuration value from THIS component's section using dot notation
        
        Examples:
            self.get_config('grid.nx')  # Gets self.config['grid']['nx']
            self.get_config('physics.mixing_scheme')
            self.get_config('timestep.ocean', default=3600)
        
        Args:
            key_path: Dot-separated path to config value
            default: Default value if not found
            required: If True, raise error if not found
        
        Returns:
            Configuration value
        
        Raises:
            ConfigurationError: If required=True and key not found
        """
        keys = key_path.split('.')
        value = self.config
        
        for key in keys:
            if isinstance(value, dict) and key in value:
                value = value[key]
            else:
                if required:
                    raise ConfigurationError(
                        f"Required configuration '{self.component_id}.{key_path}' not found"
                    )
                return default
        
        return value
    
    def get_global_config(self, key_path: str, default: Any = None) -> Any:
        """
        Get a value from the global configuration (outside component section)
        
        Examples:
            self.get_global_config('simulation.start_year')
            self.get_global_config('components.atmosphere')
            self.get_global_config('project.account')
        
        Args:
            key_path: Dot-separated path to config value
            default: Default value if not found
        
        Returns:
            Configuration value
        """
        keys = key_path.split('.')
        value = self.full_config
        
        for key in keys:
            if isinstance(value, dict) and key in value:
                value = value[key]
            else:
                return default
        
        return value
    
    # =====================================================================
    # Required Abstract Methods
    # =====================================================================
    
    @abstractmethod
    def validate_configuration(self) -> List[str]:
        """
        Validate component-specific configuration
        
        Check for:
        - Required parameters present
        - Values in valid ranges
        - Internal consistency
        - Compatibility with other components
        
        Returns:
            List of error messages (empty list if valid)
        """
        pass
    
    @abstractmethod
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """
        Generate component configuration files
        
        This should:
        1. Call write_component_config() to write component.yaml
        2. Generate any component-specific formats (namelists, RC files, etc.)
        3. Return list of all generated files
        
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
            Dict with keys like:
                'cores': int - number of MPI ranks
                'memory_per_core_mb': float
                'total_memory_gb': float
                'layout': list - MPI layout (if applicable)
        """
        pass
    
    # =====================================================================
    # Optional Methods (with defaults)
    # =====================================================================
    
    def get_boundary_condition_spec(self) -> Optional[Dict[str, Any]]:
        """
        Return specification of boundary conditions needed
        
        Components return a declarative dict. The generic link_bcs
        module interprets this and does the actual linking.
        
        Default implementation returns None (no BCs needed).
        Override to provide BC specification.
        
        Returns:
            Dict specifying BC requirements:
                {
                    'component': str,
                    'source_base': str,  # Relative to BC root
                    'target_subdir': str,
                    'file_groups': [
                        {
                            'name': str,
                            'required': bool,
                            'condition': str (optional),
                            'files': List[str],
                            'source_subdir': str (optional),
                        },
                        ...
                    ]
                }
            
            Or None if no boundary conditions needed.
        """
        return None
    
    def get_namelist_entries(self) -> Dict[str, Any]:
        """
        Get entries for master model namelist/config
        
        Some components may need to contribute parameters to
        a shared master configuration file.
        
        Returns:
            Dict of namelist parameters
        """
        return {}
    
    def post_setup_hook(self, exp_dir: Path) -> None:
        """
        Optional hook called after experiment setup completes
        
        Can be used for additional setup steps like:
        - Creating additional symlinks
        - Generating derived files
        - Running preprocessing tools
        
        Args:
            exp_dir: Experiment directory
        """
        pass
    
    # =====================================================================
    # Component Config Extraction (for executables)
    # =====================================================================
    
    def write_component_config(self, config_dir: Path) -> Path:
        """
        Write component's configuration as standalone YAML file
        
        This extracts the component's section from the hierarchical
        experiment config and writes it as a separate file that the
        component executable can read.
        
        Args:
            config_dir: Target directory for config file
        
        Returns:
            Path to written config file
        """
        config_file = config_dir / f"{self.component_id}.yaml"
        
        # Get the component's configuration section
        component_config = self._prepare_component_config()
        
        # Add warning header
        header_comment = (
            f"# {self.component_id.upper()} Configuration\n"
            f"# Extracted from experiment configuration\n"
            f"# Component: {self.component_id}\n"
            f"# \n"
            f"# ⚠️  This file is auto-generated from experiment_metadata.yaml\n"
            f"# ⚠️  To modify: Edit experiment_metadata.yaml and regenerate\n"
            f"# ⚠️  Command: python update_component_configs.py <exp_dir>\n\n"
        )
        
        with open(config_file, 'w') as f:
            f.write(header_comment)
            yaml.dump(component_config, f, default_flow_style=False, sort_keys=False)
        
        logger.debug(f"Wrote component config: {config_file}")
        
        return config_file
    
    def _prepare_component_config(self) -> Dict[str, Any]:
        """
        Prepare component configuration for writing
        
        Default implementation returns the component's config section.
        Override to add computed values, resolve references, etc.
        
        Returns:
            Configuration dict ready to write
        """
        import copy
        config = copy.deepcopy(self.config)
        
        # Add simulation info (components often need this)
        config['simulation'] = {
            'start_year': self.get_global_config('simulation.start_year'),
            'end_year': self.get_global_config('simulation.end_year'),
            'calendar': self.get_global_config('simulation.calendar', 'gregorian'),
        }
        
        return config
    
    # =====================================================================
    # Boundary Condition Helpers
    # =====================================================================
    
    def evaluate_bc_conditions(self, bc_spec: Dict[str, Any]) -> Dict[str, Any]:
        """
        Generic condition evaluator for BC specifications
        
        Filters file_groups based on conditions.
        
        Default conditions available:
        - cold_start / warm_start
        - coupled / uncoupled
        - Any boolean values in component config (e.g., use_tides)
        
        Args:
            bc_spec: Boundary condition specification
        
        Returns:
            Filtered BC specification
        """
        spec = bc_spec.copy()
        
        # Build condition context
        conditions = self._build_condition_context()
        
        logger.debug(f"BC conditions for {self.component_id}: {conditions}")
        
        # Filter file groups based on conditions
        filtered_groups = []
        for group in spec.get('file_groups', []):
            if self._should_include_bc_group(group, conditions):
                filtered_groups.append(group)
                logger.debug(f"  Including BC group: {group['name']}")
            else:
                condition = group.get('condition', 'none')
                logger.debug(f"  Skipping BC group: {group['name']} (condition: {condition})")
        
        spec['file_groups'] = filtered_groups
        
        return spec
    
    def _build_condition_context(self) -> Dict[str, bool]:
        """
        Build condition evaluation context
        
        Override in subclass to add component-specific conditions
        
        Returns:
            Dict of condition_name -> bool
        """
        conditions = {}
        
        # Standard conditions
        conditions['cold_start'] = self.get_global_config('simulation.start_type', 'cold') == 'cold'
        conditions['warm_start'] = not conditions['cold_start']
        
        # Check if coupled
        components = self.get_global_config('components', {})
        has_atmosphere = components.get('atmosphere') not in [None, 'none']
        conditions['coupled'] = has_atmosphere
        conditions['uncoupled'] = not has_atmosphere
        
        # Add component-specific boolean config values as conditions
        # E.g., mom6.physics.use_tides → condition 'use_tides'
        flat_config = self._flatten_config(self.config)
        for key, value in flat_config.items():
            if isinstance(value, bool):
                # Use just the final key as condition name
                condition_name = key.split('.')[-1]
                conditions[condition_name] = value
        
        return conditions
    
    def _should_include_bc_group(self, group: Dict, conditions: Dict[str, bool]) -> bool:
        """
        Check if a BC file group should be included
        
        Args:
            group: File group specification
            conditions: Condition evaluation context
        
        Returns:
            True if group should be included
        """
        condition = group.get('condition')
        
        if condition is None:
            return True  # No condition - always include
        
        # Evaluate condition
        return conditions.get(condition, False)
    
    def _flatten_config(self, config: Dict, prefix: str = '') -> Dict[str, Any]:
        """
        Flatten nested config to dot notation
        
        Args:
            config: Nested configuration dict
            prefix: Current key prefix
        
        Returns:
            Flattened dict with dot-notation keys
        """
        flat = {}
        
        for key, value in config.items():
            if key.startswith('_'):
                continue  # Skip metadata sections
            
            full_key = f"{prefix}.{key}" if prefix else key
            
            if isinstance(value, dict):
                flat.update(self._flatten_config(value, full_key))
            else:
                flat[full_key] = value
        
        return flat
    
    # =====================================================================
    # Utility Methods
    # =====================================================================
    
    @classmethod
    def get_grid_catalog_path(cls, model_root: Path) -> Optional[Path]:
        """
        Return path to grid catalog if component has one
        
        Override in subclasses that have grid catalogs.
        
        Args:
            model_root: Model installation root
        
        Returns:
            Path to catalog file, or None
        """
        return None
    
    @classmethod
    def get_default_config(cls, model_root: Path) -> Dict[str, Any]:
        """
        Load default configuration for this component
        
        Args:
            model_root: Model installation root
        
        Returns:
            Default configuration dict
        """
        return {}
    
    def get_history_collections(self) -> List[Dict[str, Any]]:
        """
        Get HISTORY.rc collections for this component
        
        Components can contribute output collections to HISTORY.rc
        
        Returns:
            List of collection specifications
        """
        return []
    
    def verify_boundary_conditions(self, input_dir: Path) -> bool:
        """
        Verify that boundary conditions are properly linked
        
        Optional verification after BC linking.
        Default implementation returns True (no verification).
        
        Args:
            input_dir: Input directory to verify
        
        Returns:
            True if BCs are valid, False otherwise
        """
        return True


class ConfigurationError(Exception):
    """Raised when configuration is invalid or incomplete"""
    pass
```

## Example Component Implementation

Here's what a minimal component looks like with this interface:

```python
# components/ocean/mom6/config_handler.py

from pathlib import Path
from typing import Dict, Any, List
import yaml
import logging

from component_interface import ComponentConfigHandler, ConfigurationError

logger = logging.getLogger('esm_scripting.mom6')


class MOM6ConfigHandler(ComponentConfigHandler):
    """
    MOM6 ocean model configuration handler
    
    Minimal implementation - most logic is in catalogs and base class
    """
    
    def _get_component_path(self) -> str:
        """Component directory path"""
        return "ocean/mom6"
    
    # =====================================================================
    # Required Methods
    # =====================================================================
    
    def validate_configuration(self) -> List[str]:
        """Validate MOM6 configuration"""
        errors = []
        
        # Check that grid is specified
        grid_choice = self.get_config('grid.choice')
        if not grid_choice:
            errors.append("MOM6 requires 'grid.choice' parameter")
            return errors
        
        # Validate grid exists in catalog (unless custom)
        if grid_choice != 'custom':
            try:
                catalog = self._load_grid_catalog()
                if grid_choice not in catalog['grids']:
                    available = list(catalog['grids'].keys())
                    errors.append(
                        f"Unknown MOM6 grid: '{grid_choice}'. "
                        f"Available: {available}"
                    )
            except Exception as e:
                errors.append(f"Could not load grid catalog: {e}")
        
        # Check atmosphere compatibility (MOM6 only works with specific resolutions)
        atm_res = self.get_global_config('geos_agcm.resolution')
        if atm_res and atm_res not in ['c12', 'c90', 'c180']:
            errors.append(
                f"MOM6 only supports atmosphere resolutions: c12, c90, c180. "
                f"Got: {atm_res}"
            )
        
        return errors
    
    def generate_config_files(self, config_dir: Path) -> List[Path]:
        """Generate all MOM6 configuration files"""
        generated = []
        
        logger.debug("Generating MOM6 config files...")
        
        # 1. Write component YAML (for MOM6 executable to read)
        mom6_yaml = self.write_component_config(config_dir)
        generated.append(mom6_yaml)
        logger.debug(f"  Generated: {mom6_yaml.name}")
        
        # 2. Generate MOM_input (Fortran namelist format - legacy)
        mom_input = self._generate_mom_input(config_dir)
        generated.append(mom_input)
        logger.debug(f"  Generated: {mom_input.name}")
        
        # 3. Generate MOM_override
        mom_override = self._generate_mom_override(config_dir)
        generated.append(mom_override)
        logger.debug(f"  Generated: {mom_override.name}")
        
        # 4. Copy template files (diag_table, data_table, input.nml)
        template_files = self._copy_template_files(config_dir)
        generated.extend(template_files)
        
        return generated
    
    def get_resource_requirements(self) -> Dict[str, Any]:
        """Calculate MOM6 resource requirements"""
        
        grid_choice = self.get_config('grid.choice')
        
        if grid_choice == 'custom':
            # Compute from user-provided values
            layout = self.get_config('grid.layout', [1, 1])
            cores = layout[0] * layout[1]
            
            nx = self.get_config('grid.nx', required=True)
            ny = self.get_config('grid.ny', required=True)
            nz = self.get_config('grid.nz', 50)
            
            memory_gb = (nx * ny * nz * 8) / (cores * 1024**3) * 1.5
            
            return {
                'cores': cores,
                'memory_per_core_mb': (memory_gb * 1024) / cores,
                'total_memory_gb': memory_gb,
                'layout': layout,
            }
        
        # Get from catalog
        catalog = self._load_grid_catalog()
        grid_info = catalog['grids'][grid_choice]
        
        return {
            'cores': grid_info['total_cores'],
            'memory_per_core_mb': (grid_info['memory_estimate_gb'] * 1024) / grid_info['total_cores'],
            'total_memory_gb': grid_info['memory_estimate_gb'],
            'layout': grid_info['layout'],
        }
    
    # =====================================================================
    # Boundary Conditions (uses catalog + base class helpers)
    # =====================================================================
    
    def get_boundary_condition_spec(self) -> Optional[Dict[str, Any]]:
        """
        Get MOM6 BC specification
        
        All details come from catalog or default_bc_spec.yaml
        This method just loads and evaluates conditions.
        """
        grid_choice = self.get_config('grid.choice')
        
        if not grid_choice:
            return None
        
        # Load grid catalog
        catalog = self._load_grid_catalog()
        
        if grid_choice == 'custom':
            # Load custom BC spec
            spec = self._load_bc_spec('custom_grid_bc_spec.yaml')
            return spec
        
        if grid_choice not in catalog['grids']:
            logger.error(f"Unknown grid: {grid_choice}")
            return None
        
        grid_info = catalog['grids'][grid_choice]
        
        # BC spec is in catalog
        bc_spec = grid_info.get('boundary_conditions')
        
        if not bc_spec:
            logger.warning(f"No BC specification in catalog for {grid_choice}")
            return None
        
        # Evaluate conditions using base class helper
        filtered_spec = self.evaluate_bc_conditions(bc_spec)
        
        return filtered_spec
    
    # =====================================================================
    # Helper Methods
    # =====================================================================
    
    def _load_grid_catalog(self) -> Dict:
        """Load MOM6 grid catalog"""
        catalog_path = self.component_dir / "mom6_grid_catalog.yaml"
        
        if not catalog_path.exists():
            raise FileNotFoundError(f"Grid catalog not found: {catalog_path}")
        
        with open(catalog_path, 'r') as f:
            return yaml.safe_load(f)
    
    def _load_bc_spec(self, filename: str) -> Dict[str, Any]:
        """Load BC specification file"""
        spec_file = self.component_dir / filename
        
        if not spec_file.exists():
            raise FileNotFoundError(f"BC spec not found: {spec_file}")
        
        with open(spec_file) as f:
            return yaml.safe_load(f)
    
    def _generate_mom_input(self, config_dir: Path) -> Path:
        """
        Generate MOM_input file (Fortran namelist format)
        
        Converts from hierarchical YAML to MOM6's native format
        """
        output_path = config_dir / "MOM_input"
        
        # Get grid parameters
        grid_choice = self.get_config('grid.choice')
        
        if grid_choice == 'custom':
            grid_params = {
                'NX': self.get_config('grid.nx', required=True),
                'NY': self.get_config('grid.ny', required=True),
                'NK': self.get_config('grid.nz', 50),
            }
        else:
            catalog = self._load_grid_catalog()
            grid_params = catalog['grids'][grid_choice]
        
        # Write MOM_input format
        with open(output_path, 'w') as f:
            f.write("! MOM6 Input Configuration\n")
            f.write(f"! Generated from {self.component_id}.yaml\n\n")
            
            # Grid
            f.write("! === Grid ===\n")
            f.write(f"NX = {grid_params['NX']}\n")
            f.write(f"NY = {grid_params['NY']}\n")
            f.write(f"NK = {grid_params['NK']}\n")
            f.write(f"NIGLOBAL = {grid_params['NX']}\n")
            f.write(f"NJGLOBAL = {grid_params['NY']}\n")
            
            layout = grid_params.get('layout', [1, 1])
            f.write(f"LAYOUT = {layout[0]}, {layout[1]}\n\n")
            
            # Coordinate
            coord = self.get_config('coordinate.vertical', 'z_star')
            coord_map = {'z_star': 'Z_STAR', 'sigma': 'SIGMA', 'isopycnal': 'ISOPYCNAL'}
            f.write(f"COORD_CONFIG = \"{coord_map.get(coord, 'Z_STAR')}\"\n\n")
            
            # Timestep
            dt_ocean = self.get_config('timestep.ocean', grid_params.get('DT_OCEAN', 3600))
            f.write(f"DT_OCEAN = {dt_ocean}\n\n")
            
            # Physics
            mixing = self.get_config('physics.mixing_scheme', 'KPP')
            f.write(f"USE_KPP = {str(mixing == 'KPP').upper()}\n")
            
            tides = self.get_config('physics.use_tides', False)
            f.write(f"TIDES = {str(tides).upper()}\n")
        
        return output_path
    
    def _generate_mom_override(self, config_dir: Path) -> Path:
        """Generate MOM_override file"""
        output_path = config_dir / "MOM_override"
        
        # Get coupling timestep
        heartbeat_dt = self.get_global_config('coupling.heartbeat_dt', 3600)
        
        with open(output_path, 'w') as f:
            f.write("! MOM6 Override Parameters\n")
            f.write(f"! Coupling timestep: {heartbeat_dt}s\n\n")
            f.write(f"DT = {heartbeat_dt}\n")
            f.write(f"DT_THERM = {heartbeat_dt}\n")
        
        return output_path
    
    def _copy_template_files(self, config_dir: Path) -> List[Path]:
        """Copy template files from component directory"""
        copied = []
        
        # Determine which templates to use based on grid
        grid_choice = self.get_config('grid.choice')
        
        if grid_choice == 'custom':
            return copied
        
        catalog = self._load_grid_catalog()
        grid_info = catalog['grids'][grid_choice]
        
        template_subdir = f"{grid_info['IM']}x{grid_info['JM']}"
        template_dir = self.component_dir / "templates" / template_subdir
        
        if not template_dir.exists():
            logger.warning(f"Template directory not found: {template_dir}")
            return copied
        
        # Copy template files
        for template_file in ['diag_table', 'data_table', 'input.nml']:
            src = template_dir / template_file
            if src.exists():
                dst = config_dir / template_file
                import shutil
                shutil.copy2(src, dst)
                copied.append(dst)
                logger.debug(f"  Copied template: {template_file}")
        
        return copied
    
    @classmethod
    def get_grid_catalog_path(cls, model_root: Path) -> Path:
        """Return path to MOM6 grid catalog"""
        return model_root / "components" / "ocean" / "mom6" / "mom6_grid_catalog.yaml"
```

## Key Features of This Base Class

1. **Configuration Access**
   - `get_config()` - Access component's own config with dot notation
   - `get_global_config()` - Access other sections of experiment config
   - Built-in error handling and defaults

2. **BC Specification** (New Pattern)
   - `get_boundary_condition_spec()` - Returns declarative dict
   - `evaluate_bc_conditions()` - Generic condition evaluator (from base class)
   - Components just load from catalogs/defaults

3. **Component Config Extraction**
   - `write_component_config()` - Extracts component section to standalone YAML
   - `_prepare_component_config()` - Override to add derived values

4. **Standard Methods**
   - `validate_configuration()` - Check for errors
   - `generate_config_files()` - Create all config files
   - `get_resource_requirements()` - Calculate cores/memory

5. **Optional Hooks**
   - `post_setup_hook()` - Additional setup if needed
   - `get_history_collections()` - Contribute to HISTORY.rc
   - `verify_boundary_conditions()` - Verify BCs after linking

**Result:** Component handlers are now mostly just catalog/default file lookups with minimal logic!


**User**
How can I export this discussion as json.


**ChatGSFC**
I don't have a built-in capability to export this conversation as JSON directly. However, here are your options:

## Option 1: Contact ChatGSFC Support

The ChatGSFC platform may have export features I'm not aware of:
- **ChatGSFC Support Channel** in Microsoft Teams (under ChatGSFC Team)
- **Email**: gsfc-dl-caio@mail.nasa.gov

Ask them about JSON export capabilities.

## Option 2: Manual JSON Creation

You could manually create a JSON representation of the key decisions:

```json
{
  "discussion": {
    "date": "2026-01-10",
    "topic": "ESM Configuration System Design",
    "participants": ["user", "assistant"]
  },
  "key_decisions": {
    "architecture": "component-based plugin system",
    "configuration_format": "hierarchical YAML",
    "wizard_library": "Python questionary",
    "provenance_tracking": "flat keys in _provenance section, same file as config",
    "default_precedence": "User > Community > Question > Component",
    "wizard_mode": "interactive only (not for batch)",
    "validation": "deferred to later phase",
    "bc_linking": "declarative specs in catalogs, generic linker does mechanics"
  },
  "components_identified": [
    "geos_agcm",
    "mom6",
    "mom5",
    "mitgcm",
    "data_ocean",
    "cice6",
    "cice4"
  ],
  "setup_steps": [
    "validate_configuration",
    "create_directories",
    "copy_rc_files",
    "generate_component_configs",
    "process_history",
    "link_boundary_conditions",
    "prepare_restarts",
    "calculate_resources",
    "generate_batch_scripts",
    "setup_output_structure",
    "generate_metadata"
  ]
}
```

## Option 3: Browser Developer Tools (If Web-Based)

If ChatGSFC is web-based, you might be able to:
1. Open browser Developer Tools (F12)
2. Look at Network or Console tabs
3. Find API calls that contain conversation data
4. Copy the JSON response

## Option 4: Screen Scraping Script

If you have access to the HTML, you could write a script to extract the conversation.

## Option 5: Use the Markdown File

The comprehensive markdown summary I generated earlier contains all the key information in a structured format. You could convert that markdown to JSON if needed using tools like:

```bash
# Various markdown to JSON converters exist
pandoc esm_design_summary.md -f markdown -t json -o output.json
```

---

**Best recommendation:** Contact ChatGSFC support (gsfc-dl-caio@mail.nasa.gov) to ask about export options, including JSON format.

Would you like me to generate a structured JSON summary of the key design decisions as a downloadable file instead?


