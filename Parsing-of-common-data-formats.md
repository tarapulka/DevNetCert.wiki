There are several Python libraries and approaches for parsing XML content, including:

MiniDom: the xml.dom.minidom package provides a Minimal Document Object Model (DOM) implementation or Minidom that has functionality to "pretty print" XML data or output the XML data in a more human-readable form.
ElementTree: a popular Python library to parse XML data.

Outputting XML data
To add basic XML output functionality to a Python script:

Add the following import statement to your script:
import xml.dom.minidom

This line of code imports the Minidom library.
Assign XML data to a variable such as xmlString
Add the following lines of code:
dom = xml.dom.minidom.parseString(xmlString)
xml = dom.toprettyxml()
print(xml)