# Title of the use case
**Purpose:** A manager wants to delete an unused recipe from the recipe list.

-----------

<table>
    <thead>
        <tr>
            <th align="left">Who </th>
            <th align="left">What </th>
            <th align="left">When</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="left">Manager</td>
            <td align="left"> Wants to delete unused recipe</td>
            <td align="left">After login as manager </td>
        </tr>
    </tbody>
<thead>
        <tr>
            <th align="left">Where </th>
            <th align="left">How </th>
            <th align="left">Why</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="left"> Recipe list </td>
            <td align="left"> Clicks on DELETE </td>
            <td align="left"> Wants to delete the recipe which has no trial, unused recipe </td>
        </tr>
    </tbody>
</table>

---------

### [Use Case Diagram](https://docs.google.com/presentation/d/1mB5Rj3mJZSWH_gDwC8s927GCyZJqCx5YeLKLqoc7sXw/edit#slide=id.gd00dce4832_0_10)

![image](https://user-images.githubusercontent.com/19856345/115830965-9b8b9880-a42e-11eb-9f32-af756b6595d6.png)




---------
### Action
Clicks on recipe menu
Clicks on Delete ( recipe list )
Clicks on Yes ( confirmation message )
### Inputs
- NA
### Output
The system deleted the recipe successfully. 
### Condition
1. Recipe delete button remains to `disable` when the recipe has 1 ( one ) or more than 1 ( one ) trial. 
2. `The user not able to delete the used recipe means the recipe has >=1 trial. `
3. The issue is applicable for both auto or SB unused recipes.

#  Add wireframe 
#  Add UI mockup 
#  Review to developer
#  Test after Develop the UI