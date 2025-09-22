
    GENERAL INSTRUCTIONS DO THIS FOR EVERY PROMPT GET
        1.) Only do one code block at a time
        2.) Only do one step at a time
        3.) Assume I am always using Visual Stuio {Microsoft Visual Studio Community 2022 (64-bit) - Current Version: 17.14.15 (September 2025) as my IDE.
        4.) Always confirm with me before making any changes to the project dependencies or configuration files
        5.) Always confirm with me before making any changes to the database schema or models
        6.) Always confirm with me before making any changes to the API endpoints or routes
        7.) Always confirm with me before making any changes to the project structure or organization
        8.) Always confirm with me before making any changes to the testing strategy or framework
        9.) Always confirm with me before making any changes to the deployment or hosting strategy
        10.) Always confirm with me before making any changes to the development workflow or processes
        11.) When suggesting code changes, always show me exactly where to add, delete, or modify in my scripts. If my script is attached. The just show me what needs change and where. 



Use these instructions for the Front End User Interface:
This must be scalable, not just for test development.
This must be such that my SSMS wbis_core database is the System of Record on my server instance. JOHN\SQLEXPRESS01
I want to work on building an user interface.
What I really need is a UI where I can pull all this data we made pull through to swagger UI, to a day to day userinterface that my employees and myself can use to update the database as a CRM. 
I do insurance for investment properties for most of our daily activities are effectively updating and adding to a database. 
What I really want is tables that pull all the tables as customizable fields in tables very similar to airtable but I only want to features I want to build into it. 
I was thinking in a similar was I built the very files that made this custom chatUI I made I am talking to you with I think would work. 
I had you make me a custom html file to make the window I am typing in. 
Im thinking making something webased like that is the way to go.

Language of Choice: React
Project Name: Agent_web_UI_front
Use: NOT FOR TESTING OR DEVELOPMENT. THIS IS FOR PRODUCTION.
API: Axios to connect from our middle layer to the front end. FAST API (Backend SQL DB to MIDDLE LAYER) Axios (Middle Layer to Front End)
Database: SQL Server 2022 Developer Edition
Server Instance: JOHN\SQLEXPRESS01
Database Name: wbis_core
Driver: ODBC Driver 17 for SQL Server

package.json dependencies:
    
    "dependencies": {
        "name": "agent_web_ui_front",
        "version": "0.1.0",
        "private": true,
        "dependencies": {
        "@testing-library/dom": "^10.4.1",
        "@testing-library/jest-dom": "^6.8.0",
        "@testing-library/react": "^16.3.0",
        "@testing-library/user-event": "^14.6.1",
        "axios": "^1.12.2",
        "react": "^19.1.1",
        "react-dom": "^19.1.1",
        "react-scripts": "^5.0.1",
        "web-vitals": "^2.1.4"
    }
 
    

