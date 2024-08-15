# Extracting XBRL Data

Some SEC filings include data in **XBRL (eXtensible Business Reporting Language)** format. 
**Edgartools** provides ways to extract and use this data.

## Inline vs Attached XBRL
XBRL can either be embedded in the filing or provided as attachments to the filing. 
This guide focuses on extracting XBRL from filing attachments. 

Inline XBRL is also being parsed using `HTMLDocument.from_html(html)` and the data is available but for now this parser is not completely developed.


## Listing XBRL filings
To list all filings that include XBRL use `index="xbrl"` in the `get_filings` function.

![List XBRL filings](images/xbrl_filings.png)

```python
filings = get_filings(index="xbrl")
```

## XBRL Attachments

Some forms like **424B2** offerings have only the XBRL instance document as an attachment. For these filings the XBRL parser will extract only an `XBRLInstance` class containing the data from the instance document.

```python
XBRLDocuments(filings[0].attachments)
```
![XBRLInstance Attachment](images/xbrl-instance.png)

Other forms like **10-K** have multiple XBRL attachments.
These will be parsed into an `XBRLData` class containing the `XBRLInstance` but also include information about the **labels**, the **presentation**, the **calculations** and other details that allow for precise analysis of the XBRL data.

```python
XBRLDocuments(filings[2].attachments)
```
![List XBRL Attachments](images/xbrl-attachments.png)

## Using the XBRL Parser

The XBRL parser is integrated within edgartools so it is as simple as calling `filing.xbrl()`

- If there is no attached XBRL this will return `None`.
- If there is only the XBRL instance document this will return an `XBRLInstance` object.
- If there are multiple XBRL attachments this will return an `XBRLData` object.


## XBRLInstance

The `XBRLInstance` object contains the data extracted from the XBRL instance document in a dataframe `facts`. For example, see the XBRL Instance for a **424B4**.
This has 8 facts in the dataframe.


![Instance Facts Dataframe](images/instance-facts.png)

You can query the underlying facts using pandas syntax

```python
instance.facts.query("concept=='ffd:FormTp'")
```

Alternatively you can use the convenience function
```python
instance.query_facts(concept='ffd:FormTp')
```
This is useful if the facts have dimensions, which simple XBRL do not. We will look at dimensioned facts later.

## XBRLData

XBRLData is the container for all the XBRL data extracted from the filing. It contains the `XBRLInstance` as well as the `labels`, `presentation`, `calculations` and other data that is extracted from the filing.
Importantly, it contains all the `Statement`'s extracted from the filing. These are shown when displaying the `XBRLData` object.

### Key Methods:

- `parse(instance_xml, presentation_xml, labels, calculations)`: Class method to parse XBRL documents from XML strings.
- `extract(filing)`: Class method to create an `XBRLData` instance from a `Filing` object.
- `get_statement(statement_name, ...)`: Retrieves a specific financial statement as a pandas DataFrame.
- `list_statement_definitions()`: Returns a list of available statement names.
- `get_concept_for_label(label)`: Finds the concept corresponding to a given label.
- `get_labels_for_concept(concept)`: Retrieves all labels for a given concept.



```python
filing = filings[2]
xbrl_data = filing.xbrl()
```

![XBRL Data](images/xbrl-data.png)

## Accessing Statements
 
A `Statement` is a single table from the XBRL data. This could be the financial statements like the **balance sheet**, **income statement**, or **cash flow statement**, or it could be a table with text content like disclosure text.
The first few statements in the `XBRLData` object are usually the **CoverPage** (also called **DocumentAndEntityInformtion**, and the financial statements.

Statement names are not standard among companies, so the statements table allows you to access specific statements by name or index.

## The Statements object
The `XBRLData` object contains a `Statements` variable which contains a list of statements. 

![Statements](images/statements.png)

You can access these using the bracket `[]` notation or by name using the `get_statement` function.

### Get a statement by index
Choose one of the statements from the list of statements in the `XBRLData` object using the index.

```python
statement = xbrl_data.statements[0]
```

### Get a statement by name
Choose one of the statements from the list of statements in the `XBRLData` object.

```python
statement = xbrl_data.get_statement("CONSOLIDATEDSTATEMENTOFOPERATIONS")
```

![Consolidated Statement](images/consolidated-statement.png)

