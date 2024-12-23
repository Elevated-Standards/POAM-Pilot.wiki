**Milestone changes** are recorded to document any updates, delays, completions, or modifications to the planned steps (milestones) required for resolving a POA&M item. These changes are stored as part of the item's historical record, ensuring a clear audit trail of progress and providing context for any deviations from the original plan.

------

### Key Components of Recording Milestone Changes

1. **Milestone Fields in the Database**:

   - **Planned Milestones**: Contains the original steps for resolving the POA&M item.
   - **Milestone Changes**: Logs updates, delays, or completions of milestones.
   - **Status Date**: Records the last time the milestone was updated.

   Example database model:

   ```
   class POAM(db.Model):
       id = db.Column(db.Integer, primary_key=True)
       weakness_name = db.Column(db.String(255), nullable=False)
       planned_milestones = db.Column(db.Text, nullable=True)  # Original planned steps
       milestone_changes = db.Column(db.Text, nullable=True)  # Record of updates
       status_date = db.Column(db.DateTime, nullable=True)  # Last update to the milestones
   ```

2. **Structure of Milestone Changes**:

   - Each entry in the 

     ```
     milestone_changes
     ```

      field includes:

     - A **timestamp**.
     - The **milestone number or description**.
     - A **summary of the change or update**.

   - Example format:

     ```
     2024-12-01 - Milestone 1 updated: Patch delayed due to testing issues.
     2024-12-05 - Milestone 2 completed successfully.
     ```

3. **UI Interaction**:

   - Users can log milestone changes via the web interface by submitting updates for specific milestones.

------

### Workflow for Recording Milestone Changes

1. **User Action**:
   - The user interacts with the POA&M management interface to update a milestone.
   - Example:
     - Marking a milestone as completed.
     - Documenting a delay or modification.
2. **API Endpoint**:
   - The web interface sends the updated milestone information to a backend API endpoint.
3. **Backend Logic**:
   - The backend appends the new milestone update to the `milestone_changes` field.
   - The `status_date` is updated to reflect the time of the change.
4. **Database Update**:
   - The updated milestone information is saved to the database, preserving the historical record.

------

### Code Implementation

#### Append a Milestone Change

```
from datetime import datetime

def update_milestone_changes(poam_id, milestone_update):
    """
    Append changes to the milestones for a POA&M item.
    """
    poam_item = POAM.query.get(poam_id)
    if not poam_item:
        return None

    # Append the update to the milestone_changes field
    timestamp = datetime.now().strftime('%Y-%m-%d')
    new_entry = f"{timestamp} - {milestone_update}"
    if poam_item.milestone_changes:
        poam_item.milestone_changes += f"\n{new_entry}"
    else:
        poam_item.milestone_changes = new_entry

    # Update the status_date
    poam_item.status_date = datetime.now()
    db.session.commit()
    return poam_item
```

------

#### API Endpoint for Milestone Changes

```
from flask import request, jsonify

@app.route('/poam/<int:poam_id>/log-milestone-change', methods=['POST'])
def log_milestone_change(poam_id):
    """
    API endpoint to log changes to milestones for a POA&M item.
    """
    data = request.json
    milestone_update = data.get('milestone_update')

    updated_poam = update_milestone_changes(poam_id, milestone_update)
    if updated_poam:
        return jsonify({"message": "Milestone changes logged successfully", "poam_id": updated_poam.id}), 200
    return jsonify({"message": "POA&M item not found"}), 404
```

------

#### Example UI for Logging Changes

- **Text Input**: A field for users to describe the update (e.g., "Milestone 1 delayed to 2024-12-10").
- **Submit Button**: Sends the milestone update to the backend.

------

### Example Workflow

#### Initial Milestones

- Planned Milestones

  ```
  1. Apply security patch to affected systems.
  2. Conduct vulnerability scan to confirm remediation.
  3. Submit documentation for review.
  ```

#### Milestone Changes

- User logs an update:

  - **Input**: "Milestone 1 delayed due to testing issues."

  - Result

    : The following entry is appended to 

    ```
    milestone_changes
    ```

    :

    ```
    css
    
    
    Copy code
    2024-12-01 - Milestone 1 delayed due to testing issues.
    ```

- User marks Milestone 2 as completed:

  - **Input**: "Milestone 2 completed successfully."

  - Result

    : Another entry is appended:

    ```
    yaml
    
    
    Copy code
    2024-12-05 - Milestone 2 completed successfully.
    ```

------

### Example Milestone Changes in Excel Export

When exporting POA&M data to the FedRAMP template, **Milestone Changes** are included in the appropriate column:

| **POAM ID** | **Planned Milestones**         | **Milestone Changes**                                   |
| ----------- | ------------------------------ | ------------------------------------------------------- |
| 1001        | 1. Apply security patch.       | 2024-12-01 - Milestone 1 delayed due to testing issues. |
|             | 2. Conduct vulnerability scan. | 2024-12-05 - Milestone 2 completed successfully.        |