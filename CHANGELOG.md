# Changelog

## Unreleased

- Live Chat's widget script now loads from `https://api.hibira.io/live-chat/w/v1.js`, Live Chat's new address. The old `https://chat.hibira.io/w/v1.js` keeps working; sites with a Content Security Policy should allow `https://api.hibira.io`.

## 0.4.0

- Waiting rooms: `Hibira:WaitingRoom:FailOpen` (off by default) lets visitors without a pass through when the Hibira waiting page can't be reached (timeout, network error or 5xx, checked with a 1.5 s timeout and cached 15 s). `context.IsWaitingRoomFailOpen()` marks those requests; `WaitingRoom.ReachableAsync()` is the check on its own.

## 0.3.1

- Fix: API requests are signed over the decoded path, as the server checks them, so Chat API IDs with a space or `/` no longer answer 401.

## 0.3.0

- Chat API: `IHibiraClient.ChatAsync` signs any Chat API call, with
  extension methods for the common ones (`PutConversationAsync`,
  `GetConversationAsync`, `DeleteConversationAsync`, `AddMembersAsync`,
  `RemoveMemberAsync`, `SendMessageAsync`, `ListMessagesAsync`,
  `MarkReadAsync`, `SystemMessageAsync`, `UserConversationsAsync`).
- Live Chat verified visitors: `HibiraLiveChat` (registered from the
  `Hibira:LiveChat` section) renders the widget script tag with the signed
  user ID; `HibiraLiveChat.UserHash` computes the hash on its own.

## 0.2.0

- Waiting rooms: `app.UseHibiraWaitingRoom()` with `.RequireWaitingRoom("room")`
  or `[RequireWaitingRoom("room")]`, or `app.UseHibiraWaitingRoom("/drop", "room")`
  for a path prefix, sends visitors without a pass to the Hibira queue and
  lets them in with a signed pass kept in an HttpOnly cookie
  (`HttpContext.GetWaitingRoomPass()`). `Hibira.WaitingRoom.VerifyPass` checks
  a pass anywhere.

## 0.1.1

- README images now load on nuget.org (absolute raw.githubusercontent.com
  URLs instead of repository-relative paths, which nuget.org does not show).

## 0.1.0

- `Hibira`: HTTP API client (`TriggerAsync`, `TriggerBatchAsync`,
  `SendToUserAsync`, channels and users, `TerminateUserConnectionsAsync`),
  approvals (`RequestApprovalAsync`, `GetApprovalAsync`), private, presence
  and user sign-in signatures, and webhook verification (including the
  previous secret during rotation).
- `Hibira.AspNetCore`: `HibiraHub` with the SignalR hub API: `Clients.All`,
  `Caller`, `Others`, `Group`, `OthersInGroup`, `User`, `Users`, `Client`,
  `Groups.AddToGroupAsync`, `OnConnectedAsync` / `OnDisconnectedAsync`, typed
  hubs (`HibiraHub<T>`), `IHubContext<THub>`, `[Authorize]` on hubs and
  methods, `HubException`, `[HubMethodName]`. `MapHibiraHub<T>(path)`,
  `MapHibiraWebhooks(path)`, in-memory or IDistributedCache connection store.
- `hibira-hub.js`: browser client with the `@microsoft/signalr` API, served
  as a static web asset.
- `Hibira.Client`: .NET client (Blazor WebAssembly, Blazor Server, MAUI,
  console) with the SignalR client API and automatic reconnect.
- Blazor sample and end-to-end checks against a real server.
