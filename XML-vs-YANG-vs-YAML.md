A _**data model**_ is a well understood and agreed upon method to describe "something"

# YANG
**YANG** is a data modeling language, i.e. it is a language for describing data models. YANG is a very structured and strongly typed language.

* Every data model is a **module**, a self-contained top-level hierarchy of nodes.
* Data types can be **imported** from another YANG module or defined within a module.
* It uses **containers** to group related nodes.
* It uses **lists** to identify nodes that are stored in sequence.
* Each individual attribute of a node is represented by a **leaf**.
* Every leaf must have an associated **type**.

The YANG language is used to write YANG _**data models**_. An individual data model, called a "YANG Module" describes some aspect of networking.

Although anyone can write a YANG model, the most frequently-used models come from:
* Standards bodies or community groups such as the IETF and OpenConfig
* Networking equipment and software vendors

One very helpful tool for working with YANG data models is _**pyang**_, a YANG validator, converter, and code generator written in Python.

YANG modules are constructed to create standard data models for network data.

### Example of yang definition file:
```
grouping config-snmp-server-grouping {
      // snmp-server chassis-id *       String to uniquely identify this chassis
      leaf chassis-id {
        description
          "String to uniquely identify this chassis";
        type string;
      }
      // snmp-server community *
      list community {
        description
          "Enable SNMP; set community string and access privs";
        
        key "name";
        leaf name {
          type string;
        }
        leaf view {
          description
            "Restrict this community to a named MIB view";
          type string;
        }
        choice access-choice {
          leaf RO {
            description
              "Read-only access with this community string";
            type empty;
          }
          leaf RW {
            description
              "Read-write access with this community string";
            type empty;
          }
        }
```

YANG data sent to or from a network device will be formatted in either XML or JSON depending on the protocol (ex: NETCONF or RESTCONF).

# XML 

XML code example:
```
<device>
    <Hostname>Lin01</Hostname>
    <IPv4>10.10.133.1</IP4>
    <IPv6> </IPv6>
  </device>
```

XML provides structure to those data fields. XML doesn't do anything with the data. It just provides structure and consistency.

The main structure of an XML document is tree-like. The tree consists of different types of nodes:
* document node
* elements
* data
* processing instructions
* comments

XML has no predefined tags.An XML document that contains data is also sometimes referred to as an XML payload. XML document must have one and only one root element.

The basic unit of an XML document is called an element. Each XML element must conform to the following rules to be considered "well-formed":

* Each XML element must have a start-tag and end-tag. The tags are enclosed in angle brackets. For example, <device>...</device>. Unlike HTML, the closing tag is mandatory.
* An empty-element tag (or standalone tag) must be properly closed. For example, <IPv6/> or <IPv6></IPv6>.
* An XML element includes its start-tag, enclosing character data and/or child elements, and the end-tag.
* The element's name can contain letters, numbers, and other Unicode characters, but NOT white spaces.
* The element's name must start with a letter, underscore "_", or colon ":", but cannot start with certain reserved words such as xml.
* Each XML document must have one (and only one) root element.
* XML elements must be properly nested. For example, ```<device><Hostname>...</device></Hostname>``` is incorrectly nested.The correct nesting is: ```<device><Hostname>...</Hostname></device>```.
* XML is case sensitive. For example, ```<Hostname>``` and ```<hostname>``` are considered two different elements.
* The start-tag may contain attributes in the form of ```attribute_name="attribute_value"```. Attributes are used to provide extra information about the element. Unlike HTML, the attribute_value of an XML attribute must be properly quoted (either in double quotes or single quotes).
* Certain characters, such as **<**, **>**, which are used in XML syntax, must be replaced with entity references in the form of **&entity_name;**. XML has five pre-defined entity references:
* *  ```&lt;``` (<)
* *  ```&gt;``` (>)
* *  ```&amp;``` (&)
* *  ```&quot;``` (")
* *  ```&apos;``` (').
* XML comments can be used in the form ```<!-- comment texts -->```, which is the same as HTML.
* Unlike HTML, white spaces in the text are preserved.
* A new-line character is represented by a Line Feed (LF) character (0AH).

# JSON

JSON: JavaScript Object Notation.

JSON is a syntax for storing and exchanging data.

### JSON Syntax rules:
* Data is in key/value pairs. A key is always in double quotes, followed by a colon, followed by a value. Value must be one for the following data types:
* * a string
* * a number
* * an object (JSON object)
* * an array
* * a boolean
* * null
* !!! JSON values _**cannot**_ be one of the following data types:
* * a function
* * a date
* * undefined
* Data is separated by commas
* Curly braces hold objects
* Square brackets hold arrays

The file type for JSON files is ".json"

The MIME type for JSON text is "application/json"

## JSON vs XML
### JSON is Like XML Because:
* Both are human readable formats.
* They are both independent of any specific programming language. 
* They both can be parsed and used by lots of programming languages
* They are hierarchical (values within values)

### JSON is Unlike XML Because:
* JSON doesn't use end tag
* JSON is shorter
* JSON is quicker to read and write
* JSON can use arrays

### Powerful XML Features which are not in JSON:
* The _**XML Path Language (XPath)**_ uses "path-like" syntax to identify and navigate nodes in an XML document.
XPath contains over 200 built-in functions. XML's support of XPath means that one can perform intricate and complex searches and queries on data. However, this requires an XPath processor in the toolchain that understands XPath requests.
* _**Attributes and Namespaces**_ - You can attach metadata to XML data by using attributes. The data stays with the XML elements, which significantly helps in organising and structuring information. In addition, both elements and attributes can be marked as belonging to certain namespaces. This is useful in applications where the same XML document can be used in different ways depending on which rules are applied to the data.
* _**XML Schema and DTDs**_ - When you create an XML document in one place, modify it a few times somewhere else, and then transfer it to yet another place, you want to make sure its structure is not broken by any of these actions. The XML standard supports schema. Document Type Definition (DTD) and Schema are techniques for defining the structure of a specific type of XML documents. These techniques allow you to validate XML data, and enforce rules about the structure. For example, you can define whether an element can contain one and exactly one type of child element or multiple child elements. Schema specify sets of constraints and establish the kind of trees that are acceptable in an XML document.
* **XSL (eXtensible Stylesheet Language)** is a styling language for XML. XSLT stands for XSL Transformations. The XSL language is used for data manipulation. An XSLT is a kind of document that contains rules to transform an XML document into virtually any other format programmatically. The simplest case starts with two documents: an XML document of original data and an XSLT style sheet for transforming it. An XSLT processor applies the rules from the XSLT style sheet to the XML document to create a new, third document in XHTML, WML, SVG, or almost any other XML format.

