# Test Plan: Pass-In Java Migration Project

---

## 1. Unit Test Inventory

### 1.1 `ExceptionEntityHandler`

| Method | Class Under Test | Assertions |
|---|---|---|
| `handleEventNotFound` | `ExceptionEntityHandler` | Returns `404 NOT FOUND`, body is empty |
| `handleEventFull` | `ExceptionEntityHandler` | Returns `400 BAD REQUEST`, body contains `ErrorResponseDTO` with exception message |
| `handleAttendeeNotFound` | `ExceptionEntityHandler` | Returns `404 NOT FOUND`, body is empty |
| `handleAttendeeAlreadyExists` | `ExceptionEntityHandler` | Returns `409 CONFLICT`, body is empty |
| `handleCheckInAlreadyExists` | `ExceptionEntityHandler` | Returns `409 CONFLICT`, body is empty |

```java
// Example: ExceptionEntityHandlerTest.java
@ExtendWith(MockitoExtension.class)
class ExceptionEntityHandlerTest {

    private ExceptionEntityHandler handler = new ExceptionEntityHandler();

    @Test
    void handleEventNotFound_returns404() {
        ResponseEntity response = handler.handleEventNotFound(new EventNotFoundException("not found"));
        assertEquals(HttpStatus.NOT_FOUND, response.getStatusCode());
        assertNull(response.getBody());
    }

    @Test
    void handleEventFull_returns400WithBody() {
        ResponseEntity<ErrorResponseDTO> response = handler.handleEventFull(new EventFullException("Event is full"));
        assertEquals(HttpStatus.BAD_REQUEST, response.getStatusCode());
        assertNotNull(response.getBody());
        assertEquals("Event is full", response.getBody().message());
    }

    @Test
    void handleAttendeeAlreadyExists_returns409() {
        ResponseEntity response = handler.handleAttendeeAlreadyExists(new AttendeeAlreadyExistException("exists"));
        assertEquals(HttpStatus.CONFLICT, response.getStatusCode());
    }

    @Test
    void handleCheckInAlreadyExists_returns409() {
        ResponseEntity response = handler.handleCheckInAlreadyExists(new CheckInAlreadyExistsException("exists"));
        assertEquals(HttpStatus.CONFLICT, response.getStatusCode());
    }
}
```

---

### 1.2 `AttendeeController`

| Method | Assertions |
|---|---|
| `getAttendeeBadge` | Returns `200 OK`, response body is non-null `AttendeeBadgeResponseDTO`, delegates to `AttendeeService` |
| `registerCheckIn` | Returns `201 CREATED`, `Location` header matches `/attendees/{attendeeId}/badge`, delegates to `AttendeeService.checkInAttendee` |

```java
// Example: AttendeeControllerTest.java
@ExtendWith(MockitoExtension.class)
class AttendeeControllerTest {

    @Mock
    private AttendeeService attendeeService;

    @InjectMocks
    private AttendeeController attendeeController;

    @Test
    void getAttendeeBadge_returns200WithBadge() {
        String attendeeId = "abc-123";
        AttendeeBadgeResponseDTO mockResponse = new AttendeeBadgeResponseDTO(/* fields */);
        UriComponentsBuilder uriBuilder = UriComponentsBuilder.newInstance();

        when(attendeeService.getAttendeeBadge(attendeeId, uriBuilder)).thenReturn(mockResponse);

        ResponseEntity<AttendeeBadgeResponseDTO> result = attendeeController.getAttendeeBadge(attendeeId, uriBuilder);

        assertEquals(HttpStatus.OK, result.getStatusCode());
        assertNotNull(result.getBody());
        verify(attendeeService).getAttendeeBadge(attendeeId, uriBuilder);
    }

    @Test
    void registerCheckIn_returns201WithLocationHeader() {
        String attendeeId = "abc-123";
        UriComponentsBuilder uriBuilder = UriComponentsBuilder.fromUriString("http://localhost");

        doNothing().when(attendeeService).checkInAttendee(attendeeId);

        ResponseEntity result = attendeeController.registerCheckIn(attendeeId, uriBuilder);

        assertEquals(HttpStatus.CREATED, result.getStatusCode());
        assertTrue(result.getHeaders().getLocation().toString().contains("/attendees/abc-123/badge"));
        verify(attendeeService).checkInAttendee(attendeeId);
    }
}
```

---

### 1.3 `AttendeeService` *(inferred)*

| Method | Assertions |
|---|---|
| `getAttendeeBadge` | Returns valid DTO for existing attendee; throws `AttendeeNotFoundException` for unknown ID |
| `checkInAttendee` | Calls `CheckInService`; throws `AttendeeNotFoundException` if attendee missing; throws `CheckInAlreadyExistsException` on duplicate |

---

### 1.4 `PassInApplication`

| Method | Assertions |
|---|---|
| `main` | Spring context loads without errors (`@SpringBootTest` smoke test) |

```java
@SpringBootTest
class PassInApplicationTest {
    @Test
    void contextLoads() { }
}
```

---

## 2. Automated Test Plan

### 2.1 Integration Tests (Spring `@SpringBootTest` + `MockMvc`)

| Test ID | Endpoint | Scenario | Expected Result |
|---|---|---|---|
| INT-01 | `GET /attendees/{id}/badge` | Valid attendee ID | `200 OK` + badge JSON |
| INT-02 | `GET /attendees/{id}/badge` | Unknown attendee ID | `404 NOT FOUND` |
| INT-03 | `POST /attendees/{id}/check-in` | Valid first check-in | `201 CREATED` + `Location` header |
| INT-04 | `POST /attendees/{id}/check-in` | Duplicate check-in | `409 CONFLICT` |
| INT-05 | `POST /attendees/{id}/check-