# Naming tests

A test name is read far more often than the test body — usually in a failure report, without the code
in front of you. It has to say what is true of the system.

## The rules

- Snake case, fact-based. Never "should" or "when".
- **State the fact, not the mechanism.** Name the rule that holds, not the machinery that enforces it.
  Validation is not a feature of the system — "the request is rejected" is, and "an empty reservation
  id is not valid" is better still.
- Write a real English sentence, articles included. `A_lesson_id_is_required`, not `Lesson_id_required`.
- Never include the name of the method under test, or any other code element.
- Never name a type. Describe the functional rule the type participates in.
- Never reference the trigger or transport (`Http_trigger_`, `Sb_trigger_`, `ServiceBus_`). How the code is invoked is an implementation detail.
- Avoid `Can_` for behaviour that is not optional. `Can_throw_for_a_missing_school_id` reads as though
  it sometimes throws and sometimes doesn't; it always throws, so say
  `A_school_id_is_required`.
- Don't repeat the purpose of the test class in the method name.

## Worked examples

| Instead of | Write |
|---|---|
| `Throws_error_if_reservation_id_is_an_empty_guid` | `An_empty_reservation_id_is_not_valid` |
| `Throws_error_if_contact_email_invalid` | `A_contact_email_must_be_a_valid_address` |
| `Throws_error_if_level_missing` | `A_course_level_is_required` |
| `GetCompanyCreditReport_returns_credit_report_for_valid_nl_company_id` | `Returns_the_credit_report_of_a_valid_dutch_company` |
| `Can_throw_when_school_id_is_not_provided` | `A_school_id_is_required` |
| `Validates_that_the_user_type_is_known` | `The_user_type_must_be_a_well_defined_type` |
| `Can_find_a_not_found_guest_lecture` | `An_unknown_guest_lecture_is_reported_as_not_found` |

Note the shape of the good column: each one is a statement about the system that is either true or
false. That is what a failing test name should tell you.
