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
The most important section of the config. After all, it is in this section that you can set up dice rolls.

There are 2 field types in this section. This field is `dice` and `group`

**Dice** - Dais himself. In a field of this type, you specify the properties of a dice.<br>
**Group** - a group of dice. She If your dice have some common properties, they can be placed in a group.
### Dice Field
An example of a dice:
```yaml
types-of-dices:
  attack-dice:
    type: "dice"
    permission: "attack"
    language: "JavaScript"
    execution: "./script_attack.js"
    message:
      message-this-player: "You throw attack dice: $dice"
      message-other-player: "Player $thisPlayer throw attack dice: $dice"
      message-other-radius: 10
```

At first sight, you can not understand something. Let's look at each item separately.
<br></br>
#### Type
`type` - Field type. There are 2 types in total, "dice" and "group". In this example, we use the type "dice"
<br></br>
#### Permission
`permission` - The permission needed to access the dice.<br>
Permission dice is built as follows: `dicesystem[.prev_groups_permissions].permission`<br>
Here are a couple of examples to help you understand how permissions are built.
```yaml
types-of-dices:
  attack-dice:
    ...
    permission: "attack" #dicesystem.attack - This is what the finished perm will look like.
    ...
```
<br></br>
Here is an example of how groups affect permission dice.
```yaml
types-of-dices:
  group-one:
    ...
    permission: "group_one"
    ...
    group-two:
      ...
      permission: "group_two"
      ...
      attack-dice:
        ...
        permission: "attack" #dicesystem.group_one.group_two.attack - Dice is in a group, and the group is in another group. Therefore, such a permishen turned out.
        ...
```
<br></br>
And here one of the groups does not have permission.
```yaml
types-of-dices:
  group-one:
    ...
    permission: "group_one"
    ...
    group-two:
      ...
      #This group is without permissions.
      ...
      attack-dice:
        ...
        permission: "attack" #dicesystem.group_one.attack
        ...
```
<br></br>
And here both groups have no permissions.
```yaml
types-of-dices:
  group-one:
    ...
    #This group is without permissions.
    ...
    group-two:
      ...
      #This group is without permissions.
      ...
      attack-dice:
        ...
        permission: "attack" #dicesystem.attack
        ...
```
<br></br>
#### Language and Execution
`language` - A field that defines which language is used for the script/s in the `execution` field.<br>
The `execution` field contains script/s that will be executed when the dice is thrown.

Rules for this fields:
* You can specify ONLY ONE language in `language`. If a language is specified, then ALL scripts included in the `execution` field must have an extension that supports that language.
* `language` field can be omitted. Then the language of the script/s specified in the `execution` field will be determined based on the script file extension.
* In the `execution` field, you can specify multiple scripts using a list of strings.
* If the `language` field is not specified, the `execution` field can use scripts written in any available languages and with any available extension.
<br></br>
#### Message
In this field, you can configure the notification of players about their throw. This field is optional, as you can make notifications through the script.
```yaml
...
    message:
      message-this-player: "You throw attack dice: $dice" #Message to the player who made the diсe.
      message-other-player: "Player $this_player throw attack dice: $dice" #Message to nearby players about the dice.
      message-other-radius: 10 #At what distance to notify other players of a thrown dice.
...
```
Messages support the following variables:
* `$dice` - This variable stores the result of the script execution. If there are several scripts, then use a variable. `$dice_[number]`, where `[number]` is the script number from top to bottom. If the script does not return anything, it takes the value of an empty string.
* `$this_player` - This variable holds the name of the player who rolled the dice.
* `$other_player` - A variable that contains a name for each player.

### Group Field

...
