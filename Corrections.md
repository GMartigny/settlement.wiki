# Corrections

Yeah, welcome to the correcting zone. \o/

You want to make some change in this project and for that I'm thanksful.
You'll find next what you need to know.

## Issues organization
I'll try my best to keep all issue organized so you can pick easily which one suit you best.

Use and abuse of label are strongly advised. You can look after "Help wanted" to find something to do and then refine with priority.

When you want to start working on something, ask for assignement so everyone can know that you're taking care of it.

## Pull request

As long as I can, all PR will be look at and answered.

Please use clear and verbose name for PR and commit.

## Code style
Clarity is what you're aiming for. Those rules will help everyone working together.

- Identation, Identation and Identation
- Ident with 4 spaces
- Always put curly braces
- Spaces nearly everywhere
- Variable with meaningful name in cameCase
- Comment your code
- Max line length = 120

example :

    /**
     * Comment what you do
     */
    function makeBeautifulCode (code) {
        code = code || "";
        if (code.isNotPretty()) {
            return false;
        }
        else {
            return "// All good\n" + code;
        }
    }

### JSCS
You can use JSCS to check you coding style. It's already configured on the repo. Some IDE support JSCS, or you can use the command line interface.

Install using :

    npm install -g jscs

Then run :

    jscs js/