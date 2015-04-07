>`def testCreatingLocation(self):
        location = Location('Austin, TX', 'Live music capital of the world', 'austin.jpg')
        assert location.Location == 'Austin, TX'
        assert location.Location_description == 'Live music capital of the world'
        assert location.Location_image == 'austin.jpg’ 
def testModifyingLocation(self):
        location = Location('Austin', 'Live music capital of the world', 'austin.jpg')
        location.Location = 'New York, New York'
        location.Location_description = 'City that never sleeps'
        location.Location_image = 'newyork.jpg'
        assert location.Location == 'New York, New York'
        assert location.Location_description == 'City that never sleeps'
       assert location.Location_image == 'newyork.jpg'
`

The tests above are an example of unit tests written to tests our models. They test the creation of model objects and the modification of those objects after creation. 