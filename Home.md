# Welcome to the gardener wiki!

***

The plan for this project is to create a hydroponics management system.  It will start with monitoring various states of the garden, mostly concerned with the water solution.  These states include
1. pH
1. EC - Electrical Conductivity (TDS - Total Dissolved Salts) is a measurement of nutrients in the solution
1. Water Level
1. Water Temperature
1. Air Temperature
1. Air Humidity

Eventually the management portion will be added to:
1. Adjust pH up and down to keep within a user-specified range
1. Add nutrients (NPK, CaNO3, MgSO4) within a user-defined EC range
1. This step will require three peristaltic pumps, one for each portion of the nutrient solution.
1. Adjust Water Level (add water)
1. Provide Humidity via a sort of humidifier.


OOB - Order Of Battle

priorities for this project start with data structure.  if i can't figure out how i'm pulling stuff out of the database, how can i write code around that black hole? I'm sure someone else can, but that someone else isn't me, at least not at this point.

1. Database organization.

2. Create (learn) database transfer methods for python.

3. Create @app.routes for display of specific pages (pH, EC, Temp graphs, etc.).

4. Update @app.route('/settings') to allow adjustments for high/low cautions & warnings, dosing settings (ratios of NPK, CaNO3, MgSO4) and high/low limits, etc.

5. Add ability to send text/email messages when adjustments are made or parameters reach warning state.
