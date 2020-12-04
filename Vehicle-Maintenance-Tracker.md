Vehicle maintenance is something that I hate having to worry about, and I think many other non-mechanics out there feel the same way. The idea is that you have a location where you can enter the details for your vehicles and then receive periodic reminders about good vehicle maintenance (i.e. checking fluids, changing oil, rotating tires, registering vehicle, etc.) This website would also provide a place where vehicle owners can share problems, tips, and other information about their vehicle's make/model. While ideally this project would have both a website and an app, for the scope of this project we will be focusing on building the website.

Ideas for technologies:
 - Vue, Nuxt
 - Java back end that is hosted in AWS (Boot Spring)

Additional features that could be added time permitting (feel free to add to this list):
 - Info pages on fuel efficiency, lifetime of vehicle, price, etc. created from the information that users enter about their vehicles
 - Notifications about recalls or other threats/warnings having to do with your specific vehicle
 - Place where people can find a list of vehicles that fit certain search criteria
 - Forum where you can post questions that can be answered by other users or mechanics

Finalized Team:
> * Tyler Larsen
> * Jacob Williams
> * Jason Cannon
> * Caleb Lewis
> * Jared Rossberg
> * Spencer Chavez

## Status Reports
1. [26 September 2020](https://docs.google.com/spreadsheets/d/1Yl4-ndZQR0wWsqRNZ13VY2hCiL1TMOiNAbVVwKPsC0o/edit?usp=sharing)
1. [3 October 2020](https://docs.google.com/spreadsheets/d/1lKFwbVuSpi-B56Xcsj1MQAah-SZDWTd89hmv5YmnBKo/edit?usp=sharing)
1. [10 October 2020](https://docs.google.com/spreadsheets/d/1uo80nIj4urlOSQ261LOeAcy9RBJTj1Jk-MCSDMu5ZkU/edit?usp=sharing)
1. [17 October 2020](https://docs.google.com/spreadsheets/d/1oDPxy9y4gfZP_AJTK1CPe0N9udks8SDGaB6DuoZLasM/edit?usp=sharing)
1. [24 October 2020](https://docs.google.com/spreadsheets/d/1r5H3WiUWTqS7kecafLNx444sfcEEDJ5KE1YydkW6tmk/edit?usp=sharing)
1. [31 October 2020](https://docs.google.com/spreadsheets/d/111iOYgji3It8fQ1EcRbn3soJL25vgt8kBhUUZTEmPDs/edit?usp=sharing)
1. [7 November 2020](https://docs.google.com/spreadsheets/d/1kwSzCo_vZedG0ssvvRHqa6XXcI-6ritKosfW4BpVidM/edit?usp=sharing)
1. [14 November 2020](https://docs.google.com/spreadsheets/d/1saT2x5O6FUg9SqJzlLC7M66bHAbaWrur_azqOU6Afdg/edit?usp=sharing)
1. [28 November 2020](https://docs.google.com/spreadsheets/d/14jjScnlXBiwOik-48WQCMXDFdFuD-DoEx_RmEE2xs8s/edit?usp=sharing)
1. [5 December 2020](https://docs.google.com/spreadsheets/d/1ubTGud1eMTqe_EYgbq_2UTjYmG-Xa7PxxAzk3r8jEMw/edit?usp=sharing)

## Deliverables
3. [Project Requirements Document](https://docs.google.com/document/d/1lo0bPlRK1KJWZDpEGVZEhDArLz2Hi675SEImw3YKTlw/edit?usp=sharing)
4. [Gantt Chart](https://students.cs.byu.edu/~jacwilli/GantChart.jpeg)
5. [PERT Chart](https://students.cs.byu.edu/~jacwilli/PertChart.jpeg)
6. [Architecture and Design Doc](https://docs.google.com/document/d/1kHxnSiCpM9xGrnb9HAkSoitciWw1oGrqc5-DkylBDGs/edit?usp=sharing)
7. [Testing Strategy and Methods](https://docs.google.com/document/d/19qCes_YV6dDzqPUQeGuqzBeysbdhZjMBhFu06lgozdY/edit?usp=sharing)
8. [Code Reviews](https://docs.google.com/document/d/11IL-S7LFe9vj0UWWIKGiuRRRz65psHGIamLWWQ0w3b0/edit?usp=sharing)

## Helpful Documents
- [Database Schema](https://docs.google.com/document/d/114hJ_BYUhOKLFtqQaiHM-Mga6Oyf4SNg6Q_VQx5wx6s/edit?usp=sharing)
- [Architecture Diagram](https://students.cs.byu.edu/~jacwilli/architecture.jpeg)
- [API Doc](https://docs.google.com/document/d/1B0u_YIR6LZfrrXCfE9QJ1uY2BRcYKm6270Oajn3Nk04)

## Org Chart
![](https://students.cs.byu.edu/~jacwilli/org_chart.jpeg)

## Roles and Responsibilities

### Chief Architect (Jared Rossberg)
- Define API contract between frontend and backend
- Help with programming where needed (probably backend)
- Standard code practices
- Ultimate decision-maker on tooling

### Product Manager (Tyler Larsen)
- Product specifications
- QA: oversees unit tests and writes integration tests
- Reporting and team communication

### Front End 1 (Jacob Williams)
- In charge of Vue pages
- Write the client that will communicate with the backend

### Front End 2 (Spencer Chavez)
- In charge of Vue components

### Backend 1 (Caleb Lewis)
- Main Spring Boot guy

### Backend 2 (Jason Cannon)
- Database Administrator
- Oversees AWS stuff

## MVP
- Authentication
- Home Page: dashboard
- Add Vehicles Page
- Send emails (notification based on default values)