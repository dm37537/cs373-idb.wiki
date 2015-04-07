Setting up the Rackspace server was not that difficult because we followed along with the powerpoint presentation given during class at http://rack.to/cs373. Connecting to the server is usually done through SSH on a machine with an appropriate ssh key. The console was of help when not wanting to deal with setting up keys in situations like limited time or public computers.
## Flask


<< figure 2 would be here >>
### Figure 2 UML Diagram

The UML diagram above illustrates our model. We have five major tables: Job, Company, Location, Language and Skillset. The relationship we create are many-to-one relations. Each job will be mapped to one company, one location, one language and one skillset. The attributes location_ID, company_ID, Language_ID, and skillset_ID are foreign key that connects Job table to other tables. In our model, we majorily focus on Jobs.json’s entry, so it was more efficient to have Job class to be the main port for other classes to be linked to.


Model Example
`class Job(db.Model):`
        `__tablename__ = 'job'`
        `__table_args__ = {'useexisting': True}`
        `id = db.Column(db.Integer, primary_key=True, nullable=False)`
        `title = db.Column(db.Text, nullable=False)`
        `description = db.Column(db.Text)`
        `link = db.Column(db.Text)`
        `locationid = db.Column(db.Integer, ForeignKey('location.id'))`
        `companyid = db.Column(db.Integer, ForeignKey('company.id'))`
        `languageid = db.Column(db.Integer, ForeignKey('language.id'))`
        `skillsetid = db.Column(db.Integer, ForeignKey('skillset.id'))`

As seen in the example above, the models on top of a database. Currently there is only a postgresql database initialized on the cloud server. Defining the class for a model should make it easier to query since SQL will not have to be explicitly written. Next steps include replacing the logic in the API methods with model logic and binding models to templates in order to switch from a static page to a dynamic page. 
