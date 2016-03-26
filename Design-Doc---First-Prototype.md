## Prototype scenario
Transit from point A to point B.

[A]*Ship ---------------------> [B]

## Setup
You're the owner of a small ship. It starts empty at a generic, fully supplied, starport. You need to hire crew members and have them supply the ship, then have them create a flight plan for your approval before sending them on their way. The scenario should take only 1-3 minutes to complete for a totally new player.

1. Name your ship
2. Hire the captain
3. Talk to the captain and determine who to hire to fill the additional officer roles
4. After hiring the officers, speak to each officer to finish outfitting the ship. i.e. speak to the quartermaster to approve his or her purchase requests for food, water, oxygen.
5. Once the preflight checklist is complete for the ship they will request your approval to start their mission.

## Prototype goals
* Create the basic structure for ships, crew, and locations
* Settle on basic physics and math for the game world, e.g. scale, resource costs, real and perceived time
* Test a basic gameplay flow that uses interaction between the player and crew members (crew are simple AI)
* Create a basic, but usable UI that enables us to prototype ideas quickly
* Figure out how to display relevant information to the player

Stretch goals:
* Additional complexity -- additional target locations

## Backend
Three basic game objects to start: Ship, Crew, Location

Ship:
* Properties:
 * Name
 * Speed
 * Crew slots
 * Resource containers
  * Food, water, o2
* Methods to check resource use

Crew:
* Properties
 * Name
 * Role
 * Health
  * Hunger, thirst, air
 * Morale
 * Age
* Decision-making methods

Gameplay variables:
* Time

Location:
* Type, e.g. planet, station, moon, asteroid belt
* Location (probably an XYZ vector)
* For stations (the only type we're using right now)
 * Market
  * Buy/Sell resources

## UI Mockup
mockup [here](https://docs.google.com/document/d/10EAoXIkEzpGxd2UoScgTGet4tfOCqjmaDFHrF7-_pec/edit?usp=sharing)

Prototype interface goal: make something straightforward and slack-like. Sidebar is essentially a mix of an IDE's project navigator and Slack's sidebar.