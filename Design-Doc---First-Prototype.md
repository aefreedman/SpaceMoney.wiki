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

## General direction
Right now I think that focusing on the crew is the most interesting direction. In general the idea is to require you (the player) to interact with the crew of a ship in order to play the game. The crew are decision-making AI with their own desires. Eventually, the crew might have certain aptitudes, ineptitudes, fears, and idiosyncrasies that require the player to dig a little if they want to micromanage effectively.

At a high level, the point is to require the player to form good teams and keep them working well, like you might do at a start-up. From a narrative standpoint, you're not actually _on_ the ship, so you can't very well operate it yourself.

At the same time, you're running a company, so you have a board and stockholders to answer to and a profit margin to maintain (assuming space game uses kapitalism). Maybe you want to follow a vertical strategy, using a crew to gather mining resources for a refinery you acquired on a nearby planet to fund the fuel station you also own on the nearby moon. Or perhaps you want to run a commuter network, or a research company. It's almost like the dwarf part of dwarf fortress with the business part of OTTD, only the focus is more on high-level interaction and data. The thing you're doing is the same, but the way you accomplish it (the way you interact with the game system) is different. (If DF and OTTD are spatial-reasoning games with economic elements, this game would be an abstract economic game with psychological [behavioral] elements.)

At the same time, using crew as the central "engine" allows the game to almost play itself. That is to say, your role as a player is to give guidance to a collective AI. AI competitors will basically just be the same thing but with some general guidelines pre-programmed. This also allows the player to change companies without much issue.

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