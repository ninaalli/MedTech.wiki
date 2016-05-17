Welcome to the MedTech wiki!
Rebecca Sealfon (studied EvoBio, Computational Bio)

positive career trajectory - good wording. 
non-profits and research groups 
emily.h@byte.com is the point of contact person
medtech NFP

med sender - just hired their first employee. they can get any EMR from anywhere
ZoC* DoC

Review
class: used for storing one of two things - data and the ways that you are allowed to manipulate the data.
methods: ways to manipulate the data
attributes, class variables, instance variables

what is the name of the instance of the variable? OBJECT
what is another word for an object? instance of a class
attributes = fields (also refers to the columns in a database)

the goal is to see how you represent these ideas in an object oriented way.
Outline - how to build medsender

Concepts of unmet needs, translating what you need to do about them. Translating human ideas into computer ideas.
Describe an input and output on MedSender
what do you need to send and receive, so it is only dependent on you. Encapsulation

what would MedCenter need? 
input PT Name, DoB, Sex, Address, SSN 
output PT Name, DoB, SSN, Sex, Dx, Meds, Surgs, PNG, Allergies, Last note from PMD
How would it get across? HL7, FHIR, CCDA
Also have to look for relevancy for child v adult record - what is/isnt necessary.

API - application program interface
https://www.doctrly.com/healthcare-systems/
https://www.drchrono.com/api/
https://bloomapi.com/?utm_source=badge
for local, although they should be tiered-even if it takes a few min to look up, it justifies the placement of it.

the process is what takes the longest-
the engineers - they should do this beyond the business case bc its the right thing to do.

classes
Inheritance: what is the permission class level that would specify this?
Private, that not every class permission would be given to Class B.
Aggregation: one class has an object of another class - chat server aggregates chat room
Utilization

      ChatServer          EMoticonAPI Integration
User         ChatRoom
             showemoticon()
AdminUser

class chat server:
chatroom[]rooms

EMR1Connector
EMR2Connector
EMR3FileParser

patient Lookup

