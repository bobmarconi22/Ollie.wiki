# Pets - CRUD
Users should be able to view their Pets.

Users should be able to add their Pets.

Users should be able to update their Pets Info.

Users should be able to delete their Pets accounts.

  Required:
      - Name
      - Birthday
      - Breed(Pitbull, Maltese, etc)
      - Address

  Optional:
      - Special Request

  Accesses:
      - Addresses

***

# Reviews - CRUD
Users should be able to view all Reviews of a Sitter.

Users should be able to add an Review to a Sitter that they have used.

Users should be able to edit their Review for a Sitter.

Users should be able to remove their reivews from a Sitter profile.

  Required:
      - Preview Image

  Accessed through:
      - BusinessId
      - UserId
      - ReviewId (nullable)

***

# Addresses - CRUD
Users should be able to view all listed Addresses for Drop-Off-Sitting.

Users should be able to add an Address for At-Home-Sitting (private) or Drop-Off-Sitting(public).

Users should be able to update their listed Addresses.

Users should be able to delete their listed Addresses.

  Required:
      - Auth (not for view all)
      - Review
      - Rating

  Accesses:
      - User (First Name/Last Name/Location/etc.)
      - Sitter (Name/Existing Reviews/ect.)

***

# Bookings - CRUD
Users can create new Bookings for sitters to watch their Pets

Users can view all Bookings that are for their Pets or for them as sitters.

Users can edit a Bookings details

Users can Delete a Booking.

***

# Bonus: Search/Filter
Users should be able to search by name, location, and or avg stars.

Users should be able to view the results of their search.

  Search Contents:
      - Name: text box
      - Location: Miles radius (need Google API implemented first)
      - Stars: Avg rating select


***

# Bonus: Google Maps API
Users should be able to see business locations on google maps.

Add location to search

Add get directions