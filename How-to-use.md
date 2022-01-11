# How to use next-generator

### Before running any next-generator commands, you must start next-generator from the terminal(while being inside of your apps directory)

Use the command:
`nextGen` 

### you can now enter any of the available commands below:

`help` - Gives your versions readme and commands available with your version of next-generator

`init` - Creates your nextGenConfig.json file with some default settings.

`generate` - Used with the commands below to generate different components.

❗ New files will not overwrite existing ones ❗ 

### Generate all crud routes, pages, models utility functions for a specific model and its attributes.

Format : `generate crud model-name field-name:data-type field-name:data-type`

Example: `generate crud blogPost mainTitle:String description:String`
