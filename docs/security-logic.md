# Engineering the "Security Bridge"

This document outlines the logic behind the real-time link between a passenger's "Panic Button" and the Law Enforcement Dashboard.

### 1. Trigger Mechanism
When a user initiates an emergency signal in the React Native app, a high-priority `POST` request is sent to the `/api/v1/security/trigger` endpoint. 

### 2. Backend Handling (Node.js)
The server performs the following concurrent actions:
* **Database Log:** Records the event in the `emergency_logs` table (PostgreSQL/MariaDB) with a timestamp, TripID, and UserID.
* **Socket Emission:** Broadcasts a `SECURITY_ALERT` event to all authenticated clients in the 'law-enforcement' socket room.
* **Payload:** The socket payload includes:
    * Live GPS Coordinates (lat/long)
    * Vehicle License Plate Number
    * Driver and Passenger Profile Links
    * Active Trip Route

### 3. Real-Time Updates
Once the alert is active, the driver's phone enters a "high-frequency" tracking mode, pushing GPS updates every 2 seconds instead of the standard 10 seconds to ensure law enforcement has precise data.

### 4. Integration
* **Agora:** Audio recording is automatically initiated on the server-side to provide a record of the event.
