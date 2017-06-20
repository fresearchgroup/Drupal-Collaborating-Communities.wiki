1. Articles in “Needs Review”  were not visible in Needs Review Page to the editor and publisher

   Solution : Steps: 
               * Go to Structure >> Views >> Workbench Moderation : Content >> Edit
               * Select the “Needs Review page” Tab 
               * Go to Advanced >> Query settings >> select “Disable SQL rewriting” option
 
2. Communities were private by default. Content was not visible to non-members. 

   Solution : Install “Organic groups access control” module

      Steps : 
      * Install of access control and enable it
      * Go to Configuration >> OG field settings >> Bundle = “Community” , Fields = “Group Visibility">> Add field
      * Go to Content type >> Edit Community >> Manage Fields >> Add “Group Visibility” field
	
    Now the creator can select “private” or “public” option while creating a Community
 
