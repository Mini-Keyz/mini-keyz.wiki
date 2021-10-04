# Simulation

The users mainly generate simulations through our app. They fill out a dozen of fields and they get a pretty precise number of how much money they will generate from their investment.

A simulation instance snowballs this way:
- First, the user creates it with a dozen of fields x y z that are filled in the form
- Then, we enrich it with a job which adds a few important columns x y z in the database
- Then, we sent it in our FrenchTaxSystem that will retrieve taxes values