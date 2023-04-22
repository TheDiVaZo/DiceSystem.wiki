Welcome to the Config Guide

---
The `version` field is responsible for the current version of this config. Better don't touch it.

## Settings

The first thing you can see when viewing the config is the `settings` field.

In this field, you can customize the plugin the way you want.

```yaml
settings:
  evaluator:
    ...
  message:
    ...
```
We'll look at the individual customization fields below.
### Evaluator
In field `evaluator` you can connect scripting languages to the plugin.


language connection example.
```yaml
settings:
  evaluator: 
    JavaScript: #Language name
      engine: "J2V8" #An engine that will execute scripts written in this script.
      file: ".js" #What file extension must be for it to be processed by this language.
```
Now, all files that have a `.js` extension will be processed by this engine.<br>
You can specify multiple extensions as a list, but you can ONLY specify 1 engine

Example:
This example will be <b style="color: lightgreen" >correct</b>.
```yaml
settings:
  evaluator: 
    JavaScript: #Language name
      engine: "J2V8" #An engine that will execute scripts written in this script.
      file: 
        - ".js"
        - ".javascript"
```
But this example will be <b style="color: red">incorrect</b>.
```yaml
settings:
  evaluator: 
    JavaScript: #Language name
      engine: #You can't do that. There should only be one engine.
        - "J2V8"
        - "QuickJS"
      ...
```
=========<br>
By default, 4 languages are built into the plugin.
```yaml
settings:
  evaluator:
    JavaScript: #JavaScript.
      engine: "J2V8" #Engine for running JavaScript code.
      file: ".js" #The file extension where the JavaScript code will be stored.
      
    Python:
      engine: "Jython" 
      file: ".py"
      
    DenizenScript:
      engine: "Denizen" #Note that specifically here the language engine is the denizen plugin. That is why its name is given here. If you do not have it installed, then there will be an error.
      file: ".dsc"
      
    SkriptLang:
      engine: "Skript" #Same as Denizen
      file: ".sk"
```

At the moment, the plugin has **4 engines. One for each language**.

Here you can add any number of languages.

You can also connect any other scripting language. To do this, you need to learn [[how to connect addons to the plugin|AddonGuide]]

If you do not know how to program scripts in these languages for this plugin, we recommend visiting the [[this guide|ProgrammingGuide]]

## Types of dices
section under development...


