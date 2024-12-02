# Volunteers

> Volunteers are the people who volunteer and take part in various volunteering programmes.

A volunteer (student) have following information:

| Field | Field ID | Description |
| --- | --- | --- |
| Name | `name` | The name of the student. |
| ID | `id` | The ID of the student. |

---

## Common operations

The overview of the current student page is shown below:

<img src="./assets/image.png" alt="image" />

### Search for a student

Currently, there are two approach for searching for a student:

1. Search by name

    Type the name of the student in the search box, a fuzzy search will be performed automatically.

    The matching results will be displayed on the left.

2. Search by ID

    Click the search button and enter the ID.

    The matched result will be displayed.

### Add a new student

Click the add button to add a new student.

Enter the name and ID of the student.


> [!IMPORTANT]
> The ID must be unique, otherwise the operation will fail.

> [!TIP]
> The newly added student will be displayed in the list, but may not be the first one. A fuzzy search can be performed to find the student.

### Delete some students

Click the delete button to delete the selected students.

> [!WARNING]
> The operation cannot be undone, no confirmation will be asked.

> [!TIP]
> Multiple selection is supported.

### Update the information of a student

Click the update button to update the information of the selected student.

### About the multiple selection

Multiple selection can be enabled by a switch. It supports the following operations:

- Select all
- Clear selection

> [!NOTE]
> When the switch is switched off, the current selection will be cleared, except for the first one.

---

Last update: 2 Dec. 2024
