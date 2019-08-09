The majority of my work is to migrate data in the 8 years of Sustainable Vision program from 2006 to 2013 from the old VW system to the Salesforce platform. To make the migration successful, I need to make the excising files explored to form the old system to be matched with the required format and fill in the relevant information Salesforce requires.

There are a couple of key points of this process:
1.    Figure out the structure of the required dataset, and where to find those pieces of information.
To upload datasets to Salesforce, I need to first figure out what variables to include and where to find them. Matching out the required variables is a little more complicated than I expected because the lookup objects are presented as IDs in the exported datasets but as object names in the actual interfaces. However, it is crucial to have the required variables as the exact match in terms of their formats and contents, because they are the primary ways for Salesforce to recognize where the data belongs and then to put the data into the correct storages.
Another thing to keep in mind here is that although I had example variable uploaded to Salesforce and then exported to refer to the variables, the datasets needed to be uploaded in order to complete the Salesforce blanks are much less than the number of variables exported out, and many of the variables exported out were generated or gathered by Salesforce, so I did not need to reproduce everything.

2.    Gather different pieces of information from various datasets and join them with the most efficient manner.
Having figured out which variables to include, the next step is to figure out the different places of storage of those variables, such as Salesforce records, original datasets or new datasets. So, I needed to look through different resources to locate each variable.
Then, I need to code a lot of joins with the dplyr package to join datasets of different sizes, columns to be consistent into the targeted version.

3.    Sanity check for the unmatched variables.
After the initial joins, there would still be a lot of issues within those datasets. For example, when there are multiple items to match or minor inconsistencies (such as letter capitalizations, different characters in the alias, etc), the joins would not work. Therefore, I used SQL to join more items, as well as to manually change some items to be matched by changing their contents to be the correct version.

4.    Deal with missing variables
There are some missing variables that I cannot find a matching value for IDs, either because their information is inconsistent with the information on record, or because they do not exist in a record. So dealing with the missing variables, while luckily, there are not a lot of them, needs some work to look them up and see if they have a record, and if so, I match them; if not, they should be created in the record and have their information migrated manually.

5.    Make the process efficient and reproducible for other years’ datasets and datasets with similar structures.
Finally, after being done with one year’s dataset, I streamlined this process for other years. There are, of course, a lot of minor issues and differences I need to deal with in reproducing this process, so it is important to look at the details and differences in different years. But after the first 4 steps, with a logical structure of the whole migration process, reproducing them for other datasets of similar structures is much more straightforward.
 
