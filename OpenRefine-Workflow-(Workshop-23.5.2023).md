The following steps are the ones presented and worked with during the workshop on May 23th, 2023. This list is **<u>indicative</u>** of all the steps that my be needed for uploading data to Wikidata via OpenRefine.

/////////////
**Important notice (as of May 2023)**: Please use the version [3.6.2](https://github.com/OpenRefine/OpenRefine/releases/tag/3.6.2) of OpenRefine for this workshop. Newer versions do not succeed in uploading data to Wikidata.
/////////////
<br/><br/>

**Part A**
- [Import data in OpenRefine](#import-data-in-openrefine)
- [Prepare data for reconciliation and uploading](#prepare-data-for-reconciliation-and-uploading)
  - [Splitting a column into several columns](#splitting-a-column-into-several-columns)
  - [Trim leading whitespaces](#trim-leading-whitespaces)
- [Reconcile data](#reconcile-data)
  - [Adding Wikidata reconciliation services](#adding-wikidata-reconciliation-services)
  - [Matching cell values to reconciliation results](#matching-cell-values-to-reconciliation-results)

**Part B**
- [Create a Wikidata schema in OpenRefine](#create-a-wikidata-schema-in-openrefine)
  - [Design the mapping model](#design-the-mapping-model)
  - [Create the schema in OpenRefine](#create-the-schema-in-openrefine)
  - [Understanding the Wikidata schema architecture](#understanding-the-wikidata-schema-architecture)
  - [Fill in the schema](#fill-in-the-schema)
- [Upload data](#upload-data)
---
## Part A
### Import data in OpenRefine
The first step in our workflow is the import of the project file, with contains the data to be uploaded to Wikidata: [archives_notReconciled.openrefine.tar.gz](https://github.com/ikyriazi/openrefine/raw/main/workshop20230523/archives_notReconciled.openrefine.tar.gz)

<img width="505" alt="importData" src="https://user-images.githubusercontent.com/2911489/202906655-4e894fb1-f09f-4fd9-a509-5a26ea648aaa.png">

→ Alternatively, you can download the [raw data](https://github.com/ikyriazi/openrefine/raw/main/workshop20230523/data.csv) and select the option `Create project` to import them.

After importing your data your screen should look like this (open eventually the image in a separate tab, so that it looks larger):

![importData2](https://github.com/ikyriazi/openrefine/assets/2911489/bb4f977b-2e2b-4417-bcde-f29bca0ba7c1)

<!-- In order to have a better overview of your data, it is also suggested that you switch your view to seeing all datasets in a single screen. In order to do this, just click on "show `50` rows" on the top of your window:

<img width="469" alt="rows" src="https://user-images.githubusercontent.com/2911489/202911699-4043ed9e-4b59-46ce-bef0-fed46961b249.png">

As you examine now your data, you will notice that some columns include linked values (in blue), whereas other columns have only plain text. The linked values are actually <u>reconciled</u> values and they are the ones that have been matched to Wikidata items, a prerequisite for uploading our datasets to Wikidata.

A short hint on **reconciliation**: Reconciliation is the process of matching a dataset with that of an external source. We will work on it in one of the following steps.<br/><br/><br/> -->
<br/><br/>

### Prepare data for reconciliation and uploading
Before we reconcile our data (= match them with Wikidata items) and upload them to Wikidata, we need first to clean or edit them. This includes - among other things - the editing of columns, as we will see in the following exercise.
#### Splitting a column into several columns
For this part we will first work with the column `Γλώσσα τεκμηρίων`. This column includes the language(s) in which the archival items are written. As the language values have corresponding items in Wikidata, we will first need to reconcile them. However, some data (rows) include more than one languages, e.g. the Ioannis Psycharis Archive (row 3), which includes material in `Γαλλικά`, `Ελληνικά` and `Ιταλικά`. In order to reconcile these values, we will first need to get them in separate columns.

This is where the function of splitting a column into several columns comes in handy. You can find this operation at `Edit column` → `Split into several columns....` under each column, in this case under `Γλώσσα τεκμηρίων`:

<img width="416" alt="splittingColumns" src="https://github.com/ikyriazi/openrefine/assets/2911489/d6b86ff7-ec28-44cb-9c8b-074536771bf2">


In the opened-up dialog box you get the possibility to define the separator (in this case: `,`) and to remove (or not) the original column after splitting. Make sure that you uncheck the box at `Remove this column`, so that you can have a better overview of the splitting process, as well as the box at `Guess cell type`:

<img width="505" alt="splitColumns_dialogBox" src="https://github.com/ikyriazi/openrefine/assets/2911489/a98fff2a-cca6-4368-bb5a-f8f742c2c903">
<br/><br/>

→ The same principle (splitting a column) should be applied also to the column `Χρονολογία(ες) συλλογής`, so that we will get separate columns for the start and the end of the covered archival periods. 

→ After splitting the column `Χρονολογία(ες) συλλογής`, the two newly created columns **should be renamed** to `Αρχή συλλογής` and `Τέλος συλλογής` (see `Edit column` → `Rename this column...`). 

<u>Note</u>: the value `1930D` in the Ioannis Psycharis Archive indicates that this is a decade. For valid date formats to be uploaded to Wikidata, have a look [here](https://www.wikidata.org/wiki/Wikidata:Tools/OpenRefine/Editing/Schema_alignment#Dates). 


#### Trim leading whitespaces
If you check the newly created columns `Γλώσσα τεκμηρίων 2` and `Γλώσσα τεκμηρίων 3`, you will notice that the filled cells (rows 1 and 3) have a whitespace before their values. In order to reconcile these values, though, you will need first to trim the whitespaces. For this purpose we will need the operation `Trim leading and trailing whitespace` that is provided under the `Edit cells` menu: 

<img width="441" alt="trimWhitespace" src="https://github.com/ikyriazi/openrefine/assets/2911489/d7fa136e-220f-4397-a6e1-ac1413d3f3ad">

After having executed this operation, there should be no whitespace before any values in this column.<br/><br/><br/>

### Reconcile data

After having cleaned out data it is now time to match them to existing Wikidata entities before uploading them. This is what is known as **reconciliation** and in this workshop it will be applied to the columns related to the archive's title, its language and location, as well as its collection creator.

For each of the respective columns we will have to select the `Reconcile` option:
 
<img width="309" alt="startReconciling" src="https://github.com/ikyriazi/openrefine/assets/2911489/0a8cbd29-5589-481b-9804-816fc7b31cae">


#### Adding Wikidata reconciliation services
<u>The first time you will be using Openrefine</u>, it is very possible that you will have only the English **Wikidata reconciliation service** activated (by default). For our purposes, we will also install the Greek **Wikidata reconciliation service**. The difference between them lies in the language in which we receive the reconciliation results.

After having clicked on `Start reconciling...` we get the following dialog box:

<img width="901" alt="reconcileDialogBox" src="https://github.com/ikyriazi/openrefine/assets/2911489/8cc0cc1d-dd72-4630-93ab-528917d7ea0d">

In order to import the Greek Wikidata reconciliation service, we will have to click on `Add standard service...` and provide `https://wikidata.reconci.link/el/api` as the service's URL value. The service should be now added in our list of reconciliation services:

<img width="210" alt="reconciliationServices" src="https://github.com/ikyriazi/openrefine/assets/2911489/0068e2bc-5489-4404-a2e0-ea22f2316657">
<br/><br/>

Now we are ready to proceed with the main reconciliation function, which is identical for all columns.
As a rule of thumb it is suggested that you always select the option `Reconcile against no particular type` and uncheck the box at `Auto-match candidates with high confidence` in the reconciliation window. (<u>You can ignore the content in the grey area</u>, as it will be different, depending on the column you are reconciling):

<img width="900" alt="reconciliationWindow" src="https://github.com/ikyriazi/openrefine/assets/2911489/5f8e8297-bc0c-41dd-b9f4-85c7c6583bee">


By clicking on `Start reconciling...` you will trigger the reconciliation process.

#### Matching cell values to reconciliation results

After the Wikidata reconciliation has been completed, each cell should get a list of possible matches, as indicated by the following example:

<img width="207" alt="reconciliation example" src="https://github.com/ikyriazi/openrefine/assets/2911489/79b6886f-f5c6-447a-9d42-278afd745c95">

<u>It must be noted</u> that possibly a desired Wikidata item is not listed in the results list. If this is the case, we need first to try the `Search for match` option, in order to search for the desired Wikidata item ourselves. If Wikidata doesn't have a matching item at all, one can create a new item by clicking on `Create new item`. If the item has been indeed listed in the results (e.g. `Αγγλικά` in the example above), we can click on its `double tick symbol`, in order to match the item to this cell and all identical ones in the column.

→ <u>Note</u>: Since the `Τίτλος αρχείου [el]` column is our main column for creating new Wikidata entries, we should make sure that each value has been checked correctly for any matches. In case no match is found, the option `Create new item` <u>must be selected</u> in this column, otherwise no upload to Wikidata will be possible:

![Create new item](https://github.com/ikyriazi/openrefine/assets/2911489/042c054a-55e3-40e6-9f69-8e40e7e5baf7)

_By the end of the workshop all items will have been uploaded to Wikidata, so that if you are going through these steps anew, the reconciled values will look differently!_



<br/><br/>

## Part B
### Create a Wikidata schema in OpenRefine
After the reconciliation process has been completed, you should now see a green bar on top of all reconciled columns: `Τίτλος αρχείου [el]`, `Τίτλος αρχείου [en]`, `Παραγωγός`, `Φορέας / Αποθετήριο`, `Γλώσσα τεκμηρίων 1`, `Γλώσσα τεκμηρίων 2`, `Γλώσσα τεκμηρίων 3`. If you haven't reached this stage yet, or you would like to keep working from this stage on, you can import the project at its current status here: [archives_Reconciled_noSchema.openrefine.tar.gz](https://github.com/ikyriazi/openrefine/raw/main/workshop20230523/archives_Reconciled_noSchema.openrefine.tar.gz)

Our data should look like this (open image in a new tab):

<img width="1242" alt="reconciledData" src="https://github.com/ikyriazi/openrefine/assets/2911489/d83b9191-a24c-4599-9184-1832bae81f8e">
<br/><br/>

#### Design the mapping model

Our data is ready to be uploaded to Wikidata, however **we need first to create a schema** based on a mapping model, which we design ourselves:

| Archive properties (Wikidata) | Property qualifiers (required) |
| --- | --- |
| instance of / είναι ([P31](https://www.wikidata.org/wiki/Property:P31)) | |
| collection creator / παραγωγός συλλογής ([P6241](https://www.wikidata.org/wiki/Property:P6241)) | |
| start of covered period / αρχική ημερομηνία περιεχομένου ([P7103](https://www.wikidata.org/wiki/Property:P7103)) | |
| end of covered period / τελική ημερομηνία περιεχομένου ([P7104](https://www.wikidata.org/wiki/Property:P7104)) | |
| location / τοποθεσία ([P276](https://www.wikidata.org/wiki/Property:P276)) | |
| inventory number / αριθμός καταχώρησης ([P217](https://www.wikidata.org/wiki/Property:P217)) | collection / συλλογή ([P195](https://www.wikidata.org/wiki/Property:P195)) |
| language of work or name / γλώσσα του έργου ([P407](https://www.wikidata.org/wiki/Property:P407)) | |
| described at URL / περιγράφεται στο URL ([P973](https://www.wikidata.org/wiki/Property:P973)) | language of work or name / γλώσσα του έργου ([P407](https://www.wikidata.org/wiki/Property:P407)) |

<br/><br/>

#### Create the schema in OpenRefine
In order to implement the designed model, we will need to select the option `Edit Wikibase schema` in the Extensions drop-down menu:

<img width="260" alt="schemaMenu" src="https://user-images.githubusercontent.com/2911489/203305293-d880d414-3463-48c4-8c0f-dc2560ca9645.png">

You should now be able see something similar to the image below. What you see is the columns names (the reconciled ones having a green bar underneath them):

<img width="1130" alt="emptySchema" src="https://github.com/ikyriazi/openrefine/assets/2911489/bdbc03ab-61cb-467b-9096-38653b233254">

We are now ready to start creating the schema, and for this we need first to select the option `+ add item`.
<br/><br/>

#### Understanding the Wikidata schema architecture

After clicking on `+ add item`, we see the main skeleton of the schema, which includes the three main components of a Wikidata item:
- Wikidata instance (title)
- Terms
- Statements

<img width="1117" alt="emptySchema2" src="https://user-images.githubusercontent.com/2911489/203320156-3e97ff4c-c11c-4dd1-95c5-a665fead40c7.png">

These areas correspond to the main areas of a Wikidata item, as we can see in the [example](https://www.wikidata.org/wiki/Q115283337) below:

<img width="1063" alt="itemExample" src="https://user-images.githubusercontent.com/2911489/203321174-03201bbb-e3b4-44d1-86fd-e4a7b526adbf.png">

##### <u>Terms</u>

By expanding the `Terms` section of the schema, we can see that we have the possibility to add values for `Label`, `Description` and `Alias`. 

<img width="1133" alt="emptySchema3" src="https://user-images.githubusercontent.com/2911489/203330015-0ba81006-0b32-4eb9-805c-124cb6232d7b.png">

These terms together with `lang` correspond to the retrospective <u>terms</u> section of a Wikidata item:

<img width="1063" alt="itemExample_2" src="https://user-images.githubusercontent.com/2911489/203330073-5f2c8619-dc5c-4bba-8a47-405d0eea0f65.png">

##### <u>Statements</u>

The `Statements` section corresponds to the statements that constitute the core of a Wikidata item's description and follow the triple principle of `Subject (Item)` → `Predicate (Property)` → `Object (Item/Value)`. Many such statements can be refined with `qualifiers`, that can add information and refine the stated concepts. The following example on the English writer [Douglas Adams](https://www.wikidata.org/wiki/Q42) is indicative of this structure:

<img width="817" alt="statements" src="https://user-images.githubusercontent.com/2911489/203339444-eda89450-ed79-4399-877e-7798e89b5d9b.png">
<br/><br/>

#### Fill in the schema
The schema is used to describe how the data is mapped to Wikidata property values.
<!--- [add possibly a list/table of the statements and qualifiers to be filled out by the participants. use [https://www.wikidata.org/wiki/Wikidata:WikiProject_Coding_da_Vinci/Datasets#Statements](https://www.wikidata.org/wiki/Wikidata:WikiProject_Coding_da_Vinci/Datasets#Statements) and [schema.json](https://github.com/codingdavinci/data/raw/main/workshops/workshop_20221125/schema.json) as basis] --->

##### <u>Reconciled items</u>
First `add item` into the schema and **drag & drop** the reconciled column `Τίτλος αρχείου [el]` there (since we are creating Wikidata instances/items for each archive). 


##### <u>Terms</u>
Now `add terms` to the schema to specify the Wikidata item label and description for different languages.

| Item terms | Language | Term values |
| --- | --- | --- |
| Label | el | column `Τίτλος αρχείου [el]` |
| Label | en | column `Τίτλος αρχείου [en]` |
| Description | el | column `Περιγραφή [el]` |
| Description | en | column `Περιγραφή [en]` |

Your screen should now look like this (don't forget to regularly press the `Save schema` button):
![Terms within schema](https://github.com/ikyriazi/openrefine/assets/2911489/6cbb947f-cb83-4078-8a2a-3635c2d5de9e)


##### <u>Statements</u>
Now `add statements` to the schema to specify the Wikidata properties or qualifiers, to which the column values should be assigned. 
You can also specify fixed values for Wikidata properties and qualifiers, which will be common for all items.

| Property | Property values | Qualifier (required) | Qualifier values |
| --- | --- | --- | --- |
| instance of / είναι ([P31](https://www.wikidata.org/wiki/Property:P31)) | `archives / αρχείο` ([Q56648173](https://www.wikidata.org/wiki/Q56648173)) | | |
| collection creator / παραγωγός συλλογής ([P6241](https://www.wikidata.org/wiki/Property:P6241)) | column `Παραγωγός` | | |
| start of covered period / αρχική ημερομηνία περιεχομένου ([P7103](https://www.wikidata.org/wiki/Property:P7103)) | column `Αρχή συλλογής` | | |
| end of covered period / τελική ημερομηνία περιεχομένου ([P7104](https://www.wikidata.org/wiki/Property:P7104)) | column `Τέλος συλλογής` | | |
| location / τοποθεσία ([P276](https://www.wikidata.org/wiki/Property:P276)) | column `Φορέας / Αποθετήριο` | | |
| inventory number / αριθμός καταχώρησης ([P217](https://www.wikidata.org/wiki/Property:P217)) | column `Τοπικός κωδικός αναγνώρισης` | collection / συλλογή ([P195](https://www.wikidata.org/wiki/Property:P195)) | column `Φορέας / Αποθετήριο` |
| language of work or name / γλώσσα του έργου ([P407](https://www.wikidata.org/wiki/Property:P407)) | columns `Γλώσσα τεκμηρίων x` | | |
| described at URL / περιγράφεται στο URL ([P973](https://www.wikidata.org/wiki/Property:P973)) | column `URL` | language of work or name / γλώσσα του έργου ([P407](https://www.wikidata.org/wiki/Property:P407)) | `Greek / Ελληνικά` ([Q9129](https://www.wikidata.org/wiki/Q9129)) |

<br/>
After the schema has been completed, your statements should look like this (open eventually the image in a separate tab, so that it looks larger):

![Screenshot statements](https://github.com/ikyriazi/openrefine/assets/2911489/09ae5845-890e-416e-ab07-7f8ac88d2e29)


In case you haven't reached this stage, you can check the final version of the project file ([archives_Reconciled_withSchema.openrefine.tar.gz](https://github.com/ikyriazi/openrefine/raw/main/workshop20230523/archives_Reconciled_withSchema.openrefine.tar.gz)), to see how the end schema should look like in OpenRefine. 

<br/><br/>

### Upload data

In order to upload edits to Wikidata, we will need first to select the option `Upload edits to Wikibase...` in the Extensions drop-down menu:

![image](https://user-images.githubusercontent.com/1244398/203613733-a1413675-aec0-45be-bfe5-c8105d75c65e.png)

If you are not logged in to Wikidata yet, a login popup will open.

![image](https://user-images.githubusercontent.com/1244398/203614727-608ff791-c696-4499-aa3c-38c4355a7abb.png)

Enter your Wikidata account login data at `Username` and `Password` and then click `Log in`. 

An info popup may be displayed, which you should skip for now; click `Ok`. 

![image](https://user-images.githubusercontent.com/1244398/203616393-87fb3851-3569-4c22-92b9-6224848bda20.png)

Before uploading edits to Wikidata, the number of edits and any warnings are displayed as a precaution. 

![upload screen](https://github.com/ikyriazi/openrefine/assets/2911489/6780f5e5-3cda-4c5f-8fa3-5244a6cfa714)


If you are really sure that the edits can be uploaded, include a meaningful description of the edit at `summary`, e.g. "Upload Greek archives", and then click `Upload edits`.

That's all. You made it! 👏 ✨ 
