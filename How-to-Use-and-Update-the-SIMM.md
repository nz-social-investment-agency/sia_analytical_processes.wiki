The Social Investment Measurement Map (SIMM) provides people with information on what type of measures are available before they access Statistics New Zealand's Integrated Data Infrastructure (IDI). It's intended to be used during the scoping phase of a project to assess what can be measured in the IDI. The majority, but not all, of the indicators in the IDI are listed in the SIMM. These are the instructions to update the SIMM. 

Info on how to use the SIMM can be found [here](https://www.sia.govt.nz/tools-and-guides/measurement-map/simm-guide).

# Updating the SIMM
## Updating the spreadsheet
1. The raw version of the SIMM is stored as an Excel table in M&I's Product 2 Objective folder (`A9596426`). Open up this document for editing.
2. Open the `outcomes_product` tab. You can amend any of the current indicators or you can add new ones at the bottom. 
    * **Note** that there are series of drop down lists to ensure that we use the correct fields on the web version. If these drop downs need to be updated then they can be changed in the `dropdown_lists` tab.
    * There is also a `next_gen_simm_static_info` tab. This was used mainly to take stock of all the indicators that were created during an earlier project. They do not get sucked up into the SIMM unless they are explicitly in the `outcomes_product` sheet.
3. To prevent the website version being too long a table we have a compact version of the SIMM that merges some of the columns. This is stored in `website_version`. Currently you need to manually combine the following fields:
   * agency, other agency and agency 2 to get a single comma and space separated agency field
   * topic 1, topic 2 and topic 3 to get a single comma and space separated topic field
4. Email the spreadsheet to the M&I web developer who will do the remaining steps to publish the SIMM on the website.

## Creating HTML table and publishing to the web
1. Clone/pull the latest version of the SIA website git repo from `https://gitlab.cwp.govt.nz/ministry-of-social-development/siu.git` into `C:\NotBackedUp`. Work from the develop branch (`git checkout develop`).
2. Navigate to `./siu/dataviz/indicators-table/data` in File Explorer.
3. Save the `website_version` tab in the newly updated Excel spreadsheet as `table.xlsx` (save over previous version).
4. Create a CSV version which is able to be downloaded from the website called `simm-table.csv` (save over previous version). Rename headings with lower case and underscores (e.g. `Measures available` becomes `measures_available`).
5. Navigate to [codebeautify.org](https://codebeautify.org) using Chrome browser. Choose the `Excel to HTML` option. Browse for and select the `table.xlsx` spreadsheet you saved. Download the HTML file to the `data` folder (preferably with a date suffix).
6. Open the new HTML file in a text editor. Select and replace the ` style=min-width:50px` styles with an empty string in the table (i.e. using ctrl+H). Copy the HTML table from the second set of `<tr>` tags (i.e. just above where the first ID number is) down to the `</tr>` tag after the final row. Open `index.html` in the `indicators-table` folder (one level up). Paste the new table over the old table (i.e. paste it over everything between the `<tbody>` tags. Make updates in other parts of the HTML where/if needed (i.e. update or change column names or values). Also, update the 'last modified' date.
7. Use `git` to add/commit/push back to `origin develop`. Deploy to the UAT website (`http://siu-uat.cwp.govt.nz/admin`) and test the newly updated SIMM. 
8. When ready, publish and deploy to the production site.

**Need to link to pusblish/deployment page**
 