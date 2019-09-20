## Setting up the program

To run the Athena server software you need the following dependencies installed, configured and running:

- Java, version 8
- MariaDB, version >= 10

The server software may work with other Java versions but it is highly recommended to use Java version 8.
For MySQL you need MariaDB with version 10 or greater running. MariaDB is included in the default repositories of most Linux distributions and available on other platforms, too. Most Linux distributions provide a documentation with all basic setup steps for MariaDB. Check the internet for your distribution.

Make sure the MariaDB client is running. It needs a configured user with full rights for an own database. The default user and database name is 'athena'. The default value for the password can be found in the 'src/resources/METAINF/persistence.xml'-file. You should change this password for extended public runtime of the server.

Import the project as a Maven project into your development environment. Build a jar file with Maven and move it to any location you like.
For easier start/stop convention you can use the 'src/scripts/athena.sh'-script to start and stop the program. Copy the script into the folder where your server jar lies. Documentation of How-To-Use can be found within the script-file. If called with no arguments starting the jar only starts the api (accessible over e.g. http://localhost:8080/person:name=some+one). If a valid argument is provided first the respective part of the program is executed and then the api is started.\
The project fails to start if port 8080 is already used (usually by the last instance of the api) or one of the output files is still in the same folder.    

## Commandline Arguments

The following list contains arguments that can be given to the jar file when starting it via the command line (e.g. `java -jar athena-knowledgebase.jar -foo=bar -baz`). They can be provided in any order. If you do not provide any arguments, only the API service will start.

- **-scrape-paper-author-event** Provide this argument to tell the program that you want to gather conference, event, paper and author information from the ACL website
- **-scrape-acl18-info** Provide this argument to tell the program that you want to save information about the ACL 2018 conference from acl2018.org (this includes, among other things, the conference's name, location, and schedule)
- **-beginYear=\<year>** Substitute `<year>` with the first year (inclusive) of which you want to store paper and author information from the ACL website. This argument has no effect without `-scrape-paper-author-event`. If this argument is not provided, the defaut will be 2018.
- **-endYear=\<year>** Substitute `<year>` with the last year (inclusive) of which you want to store paper and author information from the ACL website. This argument has no effect without `-scrape-paper-author-event`. If this argument is not provided, the defaut will be 2018.
- **-conferences=\<conferenceList>** Substitute `<conferenceList>` with a comma separated list of conference abbreviations (found on https://aclanthology.info/). Any conference contained in this list will have its papers and authors saved into the database. Any conference _not_ in the list will _not_ have its papers and authors saved. If you don't provide this argument, all papers and authors of all conferences listed on the page  above will be included.
Example: `-conferences=ACL,TACL,NACL`
- **-parsePdf** Provide this argument together with `-scraper-paper-author-event` to save the pdf plain text to the database. At the first time models will be downloaded. This can take up to 7 hours. If this argument is not set the paper abstracts are fetched from [aclanthology.org](https://aclweb.org/anthology/) if available.   
- **-insert-tags** Provide this argument to tell the program that you want to save information about the ACL 2018 conference from acl2018.org (this includes, among other things, the conference's name, location, and schedule)


If you want to run the program with `-insert-tags`, you _have_ to run it with `-scrape-paper-author` and include the year 2018 as well due to the former relying on data from the latter.