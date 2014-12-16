A small script to import the StackOverflow XML data into SAP HANA. The XML is streamed and piped into the Hana.

Reads are done in batches of 50.000 items and the batch uploaded to the DB. Import times depends on the number of items, the number of arguments that need to be parsed from the XML and your upload speed.

### Requirements

1. NodeJS & npm
2. Run `npm install` in the scripts home directory

### Import

You have to run the script manually for every table that you want to import.

1. Create the table on HANA. Setup the DB schema with https://gist.github.com/hotzenklotz/20c423b1d8f227ddc6df
2. Open the script with a text editor and configure it:
  1. Change login credentials for the DB at the top of the script
  2. Change DATA_DIR at the top of the script
  3. Select the right dataset at the very bottom of the script
3. Run it with `node importXML`
4. Wait and get some Coffee

### Dealing with (too) large XML files
The import script is designed completely stream the large files from the beginning to the very end and import every item. Sometimes this is impractical (long wait time, connection interruptions etc) and you have to start over again. Splitting a large XML file in chunks can help. We had good success with the "xml_split" [Perl module](http://search.cpan.org/~mirod/XML-Twig/). 