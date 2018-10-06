# DmTemplate .tpl Syntax Documentation

## **_Notice_**: Draft document
The following is a draft document, current code does not follow the below spec, rather the document will be used to guide future commits. The syntax may also change or be expanded.

## Variable access

All template parsing starts with an associated list of data, each key becomes top level variables that contain their value.

`{{VAR_NAME}}` - Inserts the contents of `VAR_NAME` at the location. Sanitizing behavior controlled by interface variable (defaults to sanitizing as html)

`{{$VAR_NAME}}` - Inserts the contents of `VAR_NAME` at the location. sanitized as html.

`{{&VAR_NAME}}` - Inserts the contents of `VAR_NAME` at the location. sanitized as a url.

`{{*VAR_NAME}}` - Inserts the contents of `VAR_NAME` at the location. html is not sanitized (unsafe, only use if you know the value comes from a trusted or pre-sanitized source, or when you know the output is not going to be parsed by a browser)

\*Note: It is not currently possible to directly access the contents of an inner associated list, you must instead place the associated list into a one (or more) item list and use `{{#LIST}}` blocks to access these variables. (See below)

## Updating variables.

`{{%VAR_NAME}}` - Inserts the contents of `VAR_NAME` at the location, can be updated after the window opens. \*\***Notice:** This wraps the contents in a `<span>` tag. If you need to use updatable variables in places where html isn't parsed (such as html attributes like `<a href="?action=dothing;id={{%&VAR_NAME}}">do thing</a>`), wrap the entire html tag in update blocks (see below) (eg: `{{%}}<a href="?action=dothing;id={{&VAR_NAME}}">do thing</a>{{/%}}`) 

`{{%}}{{/%}}` - If any variable in the enclosed block gets changed by an update, the entire block is re-parsed. \*Note: This wraps the contents in a `<span>` tag, only use where such tags would be valid html.

## Escaping syntax

`{{!VAR_NAME}}` - will be replaced with the string `{{VAR_NAME}}`.

## Conditionals

`{{#IFDEF:VAR_NAME}} {{/IFDEF}}` - Parses the contents only if the value is defined, not-null, and not false. (equivalent to doing `if (var_name) dostuff` in byond.) (can be updatable)

`{{#IFNDEF:VAR_NAME}} {{/IFNDEF}}` - Parses the contents only if the value is not defined, or null, or false. (equivalent to doing `if (!var_name) dostuff` in byond.) (can be updatable)

Eg: `{{#IFDEF:%NAME}}{{NAME}}{{/IFDEF}}{{#IFNDEF:%NAME}}Person{{/IFNDEF}}</h2>`

`{{#IFEMPTY:VAR_NAME}} {{/IFEMPTY}}` -  Parses the contents if the value is an empty or invalid list. (can be updatable)

`{{#IFNEMPTY:VAR_NAME}} {{/IFNEMPTY}}` -  Parses the contents only if the value is a valid non-empty list. (can be updatable)

\*Note: noticeably missing is else and elseif, These will come in a later release.

\*Note: the `{{/}}` token does not currently parse the contents after the `/` character, meaning nothing keeps an `{{/IFNDEF}}` from closing a `{{#IFDEF}}` if the coder made a mistake. Unclosed conditionals trigger an error.

## Comments

`{{#IFDEF}}Comments here{{/IFDEF}}` - The conditional tokens do not require a variable be passed to them, allowing you to use if defs as a way of inserting comments in your template that are not output to the end user.

## Looping through lists (for/for each)

`{{#LIST:VAR_NAME}} {{/LIST}}` - A foreach block, The contents are re-parsed for each item in the list. the variables `VAR_NAME-KEY`, `VAR_NAME-VALUE`, and `VAR_NAME-INDEX` are visible to the contents of the block. If VAR_NAME-KEY is itself an associated list, a variable is created for each key that returns the value. See below for more info. (can be updatable, changes of an item, as well as inserts and deletions off the tail only trigger updates of the affected indexes, inserts and deletions in the middle or head of the list cause all indexes after the earliest affected index to be reparsed.)

`{{VAR_NAME-KEY}}` - Inside a foreach block, This contains the value of the item the foreach block is currently parsing. (the "key" of an associated key=>value pair). If this is an associated list, the contents become top level variables accessible to the foreach block.

`{{VAR_NAME-VALUE}}` - Inside a foreach block, if the key (see above) is not a number, this contains the associated value (if any). For performance reasons this value is not generated (or accessed) if nothing inside the block accesses it.

`{{VAR_NAME-INDEX}}` - Inside a foreach block, This evaluates to the index of the item the foreach block is currently parsing.

\*Note: `{{#LIST}}` blocks inherent from `{{#IFNEMPTY}}` blocks, and are only parsed if given a valid non-empty list.

Example:
```html
{{#IFNEMPTY:MESSAGES}}
	<P>You have new messages</P>
	{{#LIST:MESSAGES}}
		<P><b>Message</b> #{{!MESSAGES-INDEX}}</P>
		<P><b>From:</b> {{!AUTHOR}}</P>
		<P><b>Contents:</b> {{!MESSAGE}}</P>
		<br>
	{{/LIST}}
{{/IFNEMPTY}}
{{!#IFEMPTY:MESSAGES}}
	<P>You have no new messages</P>
{{/IFEMPTY}}
```
