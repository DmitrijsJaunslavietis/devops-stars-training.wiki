Welcome to the devops-stars-training wiki!

# Black Iron wiki

## Criteria

* Definition of ready (DoR):
1. **Clear and Concise Description**: The task is well-defined, with clear goals, and easily understandable for everyone involved.
2. **No Blockers**: There are no known issues or roadblocks that prevent work from starting.
3. **Estimations Provided**: The user story or task has been estimated by the team (e.g., in story points or time).
4. **Test Plan or Strategy**: There is a clear strategy for how the feature will be tested (unit tests, integration tests, UAT, etc.).
5. **Resource Availability**: Any resources (team members, tools, environment, etc.) needed to complete the task are available or will be during the sprint.

* Definition of done (DoD)
1. **Code Complete**: The code has been written and is fully implemented according to the acceptance criteria.
    * Lai kods tiktu uzskatīts par pabeigtu, tad ir nepieciešams, lai kods tiktu uzrakstīts un pārbaudīts pēc "*Acceptance Criteria*" prasībām.
    <br>
    Piemērs: **Jāizveido meklēšanas ievades lauks ar *debounce* funkcionalitāti**
    <br>
    *AC piemēri*:
        * Kodam jābūt ātram (optimizētam): Nedrīkst raksīt datubāzes vaicājumus, kas atpakaļ saņems lielu datu daudzumu.
        * Kodam jābūt aprakstītam: Nedrīkst atstāt funkcionalitāti neaprakstītu, it īpaši, ja kods ir grūti salasāms (piem. daudz *for* cikli)
        * Koda struktūrai jāsakrīt ar pārējo repozitoriju: Jāpieturās pie viena principa (piem. izmantot *prettier* bibliotēku), savādāk kods ir grūti salasāms.
2. **Peer Review**: Code has been reviewed by at least one other developer, and any necessary changes or improvements have been made.
3. **Bug Free**: All critical bugs and issues identified during development and testing are resolved, and the product is stable.
4. **Acceptance Criteria Met**: All acceptance criteria outlined in the user story or task are fully met, and the feature behaves as expected.
5. **Deployable**: The feature is fully deployable to the relevant environment (e.g., development or main) without further work required.

* Acceptance criteria (AC)
** Katram uzdevumam ir savs, definējās pie uzdevuma**
1. Functional Behavior: The feature must behave as expected for all specified use cases, including edge cases and error handling.
2. Usability and User Experience: Any usability considerations that should be met, such as ensuring the feature is intuitive and easy to use.
3. Performance: The system responds within the expected time frame (e.g., page load times under X seconds).

## Documentation
### Overview
The Black Iron Barbershop - single-page website designed to showcase the barbershop’s services and allow users to book appointments with individual barbers. The page is built using HTML. Users can navigate through the page, view barber profiles and book appointments.

### Header
Fixed header with sections:

Kontakti, Par Mums, Mūsu Barberi with functionality to scroll to the corresponding sections.

### Barber cards
Three barber cards, each containing:
* Barber name
* Experience details
* Pricing information (individual service and Tēvs + dēls  package)
* A "Rezervēt laiku" button for each barber

Rules:
- The header remains fixed at the top of the page
- Navigation links go to the corresponding section 
- The page background is black 


### "Rezervēt laiku" Modal
When "Rezervēt laiku" button is clicked, a modal window opens:

- Input fields for the customer name and telephone number.
- A dropdown list to select an appointment time (from 08:00 to 21:00)- by 1 hour.
Two buttons:
Rezervēt – Confirms the booking.
Aizvērt – Closes the modal without doing anything.


## License