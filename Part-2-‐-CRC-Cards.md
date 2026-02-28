# CRC cards

### Event
| Responsibilities | Collaboration |
| :---- | :---- |
| Store event details such as name, description, timestamp, place and poster | WaitingList |
| Store registration windows (start date and end date) | InvitationList |
| Store event capacity and optional waiting-list limit | FinalList |
| Store geolocation of the event (on or off) | CanceledList |
| Check if registration is open | GeolocVerification |
| Check if there is available space | EventDB |

### WaitingList
| Responsibilities | Collaboration |
| :---- | :---- |
| Maintain waiting list for an event | Event |
| Add an entrant | EntrantRecord |
| Remove an entrant | LotteryService |
| Enforce optional waiting-list limit | |
| Provide a list of users for lottery | |
| Count of waiting list | |

### InvitationList
| Responsibilities | Collaboration |
| :---- | :---- |
| Maintain invited | EntrantRecord |
| Track invitation expiration date | NotificationService |
| Track acceptance status | LotteryService |
| Track decline status | |

### FinalList
| Responsibilities | Collaboration |
| :---- | :---- |
| Maintain accepted entrants | WaitingList |
| Provide csv file | Entry |
| | CsvExport |

### CancelledList
| Responsibilities | Collaboration |
| :---- | :---- |
| Maintain cancelled entrants | WaitingListEntry |
| Record cancel reason | |

### WaitingEntrantRecord
| Responsibilities | Collaboration |
| :---- | :---- |
| Store entrant location | User |
| Store timestamp | Event |
| Return entrant interest | GeolocVerification |

### EventDetailActivity
| Responsibilities | Collaboration |
| :---- | :---- |
| Display event details | EventController |
| Display join waiting list | DeviceIdentityService |
| Display leave waiting list | |
| Display accept invitation | |
| Display decline invitation | |

### EventListActivity
| Responsibilities | Collaboration |
| :---- | :---- |
| Display Event | EventListController |
| Display Filter | |
| Display search event | |
| Navigate to EventDetailScreen | |

### EventListController
| Responsibilities | Collaboration |
| :---- | :---- |
| Request events from EventDB | EventDB |
| Apply filters | DeviceIdentityService |
| Provide event list to UI | |
| Handle navigation to EventDetailScreen | |

### EventDB
| Responsibilities | Collaboration |
| :---- | :---- |
| Load events | DBConnector |
| Save events | Event |
| Browse events | |
| Fetch events by QRcode | |

### DBConnector
| Responsibilities | Collaboration |
| :---- | :---- |
| Provide Firebase connection | EventDB |
| | UserDB |
| | QRCodeDB |
| | NotificationLogDB |

### User
| Responsibilities | Collaboration |
| :---- | :---- |
| Store name, email, optional phone number, device id | DeviceIdentityService |
| Store role(Entrant, Organizer or Admin) | UserDB |

### UserDB
| Responsibilities | Collaboration |
| :---- | :---- |
| Create User profile | DBConnector |
| Update User profile | User |
| Delete User profile | |
| Browse profiles | |
| Get user by device id | |

### QRCodeDB
| Responsibilities | Collaboration |
| :---- | :---- |
| Store QR code Id | DBConnector |
| Provide QR code lookup | EventDB |
| Make sure qr code id corresponds to an event id | |

### QRCodeActivity
| Responsibilities | Collaboration |
| :---- | :---- |
| Scan QR code| QRCodeDB |
| Get QR code | EventDB |
| Navigate to EventDetailsActivity after scan | |

### LotteryService
| Responsibilities | Collaboration |
| :---- | :---- |
| Select entrants for an event from the event waiting list | WaitingList |
| Handle all logic related to picking random winners | InvitationList |
| Support replacement draw | FinalList |

### NotificationService
| Responsibilities | Collaboration |
| :---- | :---- |
| Encapsulate notification details | NotificationDB |
| Deliver notifications | User |
| Support templates for common messages | Event |
| Log notification for audit/debug | |
| Mark notification status (sent/failed/read) | |

### NotificationDB
| Responsibilities | Collaboration |
| :---- | :---- |
| Store Notification Logs (send/failed/read) | DBConnector |
| Query logs for Admin audit/debug | NotificationService |
| Support User View Notification History| |

### CsvExport
| Responsibilities | Collaboration |
| :---- | :---- |
| Convert final list to CSV | FinalList |

### DeviceIdentityService
| Responsibilities | Collaboration |
| :---- | :---- |
| Map device id to user id | User |
| | UserDB |

### GeolocService
| Responsibilities | Collaboration |
| :---- | :---- |
| Ask android device for location | EventPolicyService |
| Records | |
| Returns it | |

### GeolocPolicy
| Responsibilities | Collaboration |
| :---- | :---- |
| Tell user that the location is required for this app | WaitingListEntry |
| Represent geolocation requirement | GeolocService |

### EventPolicyService
| Responsibilities | Collaboration |
| :---- | :---- |
| Check conditions when joining waiting list request | Event |
| Check conditions when accepting invitations | WaitingList |
| | InvitationList |
| | FinalList |
| | GeolocPolicy |