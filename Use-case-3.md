## ⬅️ #28 CC Use Case Meta
- Prior Step: #29 
- Next Step: #31

## 😄 User Story
- #17 
- #20 
- #19
## 📷 Wireframe
- [Desktop view](https://docs.google.com/presentation/d/1hAwkdvy7Hrz4NUR3G0ovWQf9gj_EEfoFjC0Q9JFQNEg/edit#slide=id.ge32267e487_0_0)
- [Mobile/ responsive view](https://docs.google.com/presentation/d/1hAwkdvy7Hrz4NUR3G0ovWQf9gj_EEfoFjC0Q9JFQNEg/edit#slide=id.gb800a110b5_0_7)
##  📝  UI Mockup
- [Desktop view](https://docs.google.com/presentation/d/1DGdXoQiyn28-UuwPYF9jywLNkBCsXivHz26RKelDKwM/edit#slide=id.ge2a6217e24_1_2)
- [Mobile/ responsive view](https://docs.google.com/presentation/d/1DGdXoQiyn28-UuwPYF9jywLNkBCsXivHz26RKelDKwM/edit#slide=id.ge4b8bf7d8f_0_215)

## 📜 Workflow
Action | Result | UI
-- | -- | -- 
Logs in to the system | Sees this screen, but no lead details displayed | ![image](https://user-images.githubusercontent.com/34859259/125742630-d9c16ddb-858c-49b2-8085-0908d6f1f4c8.png)
Search for a lead | View lead details | ![image](https://user-images.githubusercontent.com/34859259/125739629-5aae1ee5-e468-4415-be6e-d022060dd051.png)
Select lead from list of 10. If there are zero unassigned leads, then show message "No Unassigned Leads" instead of the table  | View lead details | ![image](https://user-images.githubusercontent.com/34859259/125740380-15a88384-e65a-423d-9f6e-df6a349b3279.png)
Click on de-emphasized lead | Toast message - `Lead is being processed by another call center executive` | NA|NA
Clicks on `VIEW ALL` in list of 10 | Goes to Lead list view #32 | ![image](https://user-images.githubusercontent.com/34859259/125740539-35e6ac4d-98d3-44f4-8b2d-d8c9e9e5e829.png)
Goes to insights, clicks on info icon | Sees tariff breakdown | ![image](https://user-images.githubusercontent.com/34859259/125740845-80fa4e12-09b3-478c-9179-1725927374cb.png)



## ❗ Logic, Validation and Messages
### Unassigned lead
1. Any leads not processed by the Call center (CC) are termed `unassigned leads`
2. CC Agent only sees unassigned leads in this screen.

### De-emphasized Lead
1. Once an unassigned lead is opened by a CC Agent, it is not available for viewing by any other system user. 
2. If the user closes the lead without saving any data, then the lead is available to all users.

### Search for a lead
- Maximum length: 10 characters. User cannot type more than 10 char.
- Search box has autosuggest feature
- 2 digits required before autosuggest starts working
- Searches for matching mobile number of unassigned leads
- Search results exclude de-emphasized leads

### Select lead for recent leads list
- Recent leads list displays 10 most recent unassigned leads, most recent first (desc by date/time)
- If any of these 10 unassigned leads are being viewed by a CC agent, then text is deemphasized.
- If user clicks on deemphasized text, they receive a toast message `Lead is being processed by another call center executive`, with a dismiss button. Toast message fades out after 3 seconds.

### View details
1. Form to be filled by CC Agent - see issue #31 for details
2.  Suggested Script - predefined content
    - `Hello, my name is XYZ, and I’m calling from Tata Power Solar. You recently visited our website and used the solar calculator and must have received recommendations on different options for going solar. In case you would like further clarifications, pls let us know a suitable time to contact you so that I can arrange for someone from our sales team to get in touch with you.`
3. Insights - details in next section

### View details > Insights
![image](https://user-images.githubusercontent.com/20471068/127674291-7ea6c826-c91b-456e-ad09-4b16c1835a05.png)

Expandable section. Default state: open. Contains the following information:
1. Electricity Bill
2. Average Tariff
3. 2 groups of options shown to homeowner
    - Off-grid, with 2 sub-options - `Budget` and `Comfort`
    - Grid-tied, with 2 sub-options - `Usage-based` and `Maximum`
    - Each sub-option shows system size and savings, such as `3.2kW / 49% Savings`
4. _Note: in case web calculator returns less than 4 options, the area occupied by the missing options is left blank._