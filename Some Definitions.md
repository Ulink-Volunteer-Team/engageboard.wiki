# Some Definitions

**EngageBoard** is a web application that allows you to track volunteer hours, recruitment information and more.

Here is a list of some common keywords that might appear frequently in the wiki:

---

## Keywords

### Volunteers

Sometimes referred to as "Students"

> The people who volunteer and take part in various volunteering programmes.

Fields of Volunteers:

| Field | Field ID | Description |
| --- | --- | --- |
| Name | `name` | The name of the student. |
| ID | `id` | The ID of the student. |

The following is the schema of the `Student` object:

```typescript
type StudentType = {
    name: string,
    id: string,
}
```

### Recruitments

> The recruitments themselves or their information for the different volunteer programmes.

Fields of Recruitments:

| Field | Field ID | Description |
| --- | --- | --- |
| Department | `department` | The department of the recruitment. |
| Form Filled By | `formFilledBy` | The person who filled out the form. |
| Event Name | `eventName` | The name of the event. |
| Event Time | `eventTime` | The time of the event. |
| Volunteer Hours | `volunteerHours` | The hours that the volunteers have volunteered in the various volunteer programs. |
| Additional Notes | `additionalNotes` | Any additional notes that the volunteers may have. |

The following is the schema of the `Recruitment` object:

```typescript
type RecruitmentDataType = {
    id?: string,
    department: string,
    formFilledBy: string,
    eventName: string,
    eventTime: number,
    volunteerHours: number,
    additionalNotes: string,
}
```

### Volunteer Hours

> The number of hours the volunteer has volunteered in the different volunteer programmes, in integers.

### Event

> An event is a link between a volunteer and a recruitment. In other words, an event is a record of a volunteer's involvement in a particular recruitment.

Fields of Event:

| Field | Field ID | Description |
| --- | --- | --- |
| Event ID | `eventID` | The ID of the event. |
| Student ID | `studentID` | The ID of the student. |

The following is the schema of the `Event` object:

```typescript
type EventRecordType = {
    eventID: string,
    studentID: string,
}
```

---

Last update: 2 Dec. 2024
