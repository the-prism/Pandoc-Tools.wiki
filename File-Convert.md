# File Convert
Windows application written in C# that improves upon Auto Convert by adding more features for ease of use.
The application supports a settings file that can define multiple presets of input and output folders.

Since it's a java command line application it must be invoked from a terminal. Example `java -jar AutoConvert.jar`.

## Arguments
There are 3 argument commands that can be provided when invoking the application to speed up the process.

`-i` will set the input file extension.\
`-o` will set the output folder.\
`-f` will set the output format.

Providing all these arguments will allow the application to run without asking for user input.

## Settings
The application will save a settings file in `MyDocuments\Asra-Notion\FileConvert`.
This xml file can be edited to customize the application settings.
Here is an example of the xml settings file.

```xml
<Settings xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <InputFormat>.docx</InputFormat>
  <OutputFormat>.md</OutputFormat>
  <InputFolder>
    <string>Input A</string>
    <string>Input B</string>
    <string>Input C</string>
  </InputFolder>
  <UseOutputFolder>true</UseOutputFolder>
  <OutputFolder>
    <string>Output A</string>
    <string>Output B</string>
    <string>Output C</string>
  </OutputFolder>
  <SelectedOutput>2</SelectedOutput>
  <PromptSave>false</PromptSave>
</Settings>
```