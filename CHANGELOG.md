# Osysharp.MicrosoftGraph — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `GraphAttendee` → `GraphClient.Attendee` (a class)
  - `GraphCreateEventRequest` → `GraphClient.CreateEventRequest` (a class)
  - `GraphDateTimeZone` → `GraphClient.DateTimeZone` (a class)
  - `GraphDriveItem` → `GraphClient.DriveItem` (a class)
  - `GraphDriveItemPage` → `GraphClient.DriveItemPage` (a class)
  - `GraphEmailAddress` → `GraphClient.EmailAddress` (a class)
  - `GraphError` → `GraphClient.Error` (a class)
  - `GraphErrorEnvelope` → `GraphClient.ErrorEnvelope` (a class)
  - `GraphEvent` → `GraphClient.Event` (a class)
  - `GraphEventPage` → `GraphClient.EventPage` (a class)
  - `GraphFileFacet` → `GraphClient.FileFacet` (a class)
  - `GraphItemBody` → `GraphClient.ItemBody` (a class)
  - `GraphLocation` → `GraphClient.Location` (a class)
  - `GraphMessage` → `GraphClient.Message` (a class)
  - `GraphMessagePage` → `GraphClient.MessagePage` (a class)
  - `GraphOutgoingMessage` → `GraphClient.OutgoingMessage` (a class)
  - `GraphRecipient` → `GraphClient.Recipient` (a class)
  - `GraphSendMailRequest` → `GraphClient.SendMailRequest` (a class)
  - `GraphSubscription` → `GraphClient.Subscription` (a class)
  - `GraphUploadSession` → `GraphClient.UploadSession` (a class)
  - `GraphUser` → `GraphClient.User` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.MicrosoftGraph@1;`, then the calls above.
