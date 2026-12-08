---
order: 3
---

# The apps

What each app of the tablet does for the officers. A department only sees the apps of its line in `Config.Departments`, and a button only shows when the officer's rank may use it. The rank each action needs is set in `Config.Grades`, see [Ranks](#ranks).

## The #ID

Every person and every vehicle gets a number of the tablet the first time it is shown, for example `#5412`. It stays the same and is shown on the profile. Typing `#5412` into a search opens exactly that person or vehicle, also when the search would need more characters.

## Persons

**Citizen search** finds people by first and last name (upper and lower case do not matter) or by `#ID`. A search needs at least `Config.Limits.search` characters and shows up to 30 people with name, `#ID`, gender, birthday and status. On Qbox, QBCore and ESX it reads every character of the framework, online or not. On standalone it knows every player who joined while the tablet ran, under their FiveM name.

A click on a row opens the person's profile.

### The profile

| Part | What it shows |
|------|---------------|
| Photo | The mugshot, or "No image". |
| First name, last name, birthday, gender | From the framework. |
| ID | The `#ID` of the tablet. |
| Status | Wanted (red) or Not Wanted (green). |
| Job | The job the person has right now while they are online, else the stored one. |
| Phone number | The number of di_phone while it runs, else the framework's. `-` when there is none. |
| Licences | One tile per line of `Config.Licenses`. A held license is lit. |

The buttons on the right:

| Button | What it does | Rank |
|--------|--------------|------|
| Change Status | Sets the person wanted or not wanted. | `status` |
| Vehicles | The vehicles the person owns. A click opens a vehicle. | `search` |
| File Charges | Opens the charges panel. | `charges`, or `editCharges` while the open file has charges |
| Remove Licence | Takes licenses away. | `licenses` |

### The open file

A person has at most one open file. It shows its number, the date it was opened, the sum of its fines with the number of charges, and the sum of its jail time. Below it, one row per charge: the law, its fine, its jail time and the officer who filed it.

- **File Charges** (or the pencil on the open file) opens the charges panel. It lists the laws by category, with a search and a tab "Already Selected". A strip at the top sums up the charges, the fine and the jail time of the selection. Tick the laws the person broke and press **File Charges**. Without an open file, the first charge opens a new one. An officer with only the `charges` rank can add laws but not untick them; one with only `editCharges` can only untick.
- **Withdraw** next to a charge takes it out of the file again, after a second click. Rank `editCharges`.
- **Close file** closes the file after a second click. It moves to the File History and cannot be changed any more. A file without charges is deleted instead. Rank `closeFile`.

Two officers can work on the same file at once. A save only adds and takes out what that officer changed, so charges another officer filed in the meantime stay in the file.

A charge keeps the label, the fine and the jail time of its law as they were when it was filed. The person gets a message when charges are filed against them while they are online (`Config.NotifyTarget.charges`).

> [!IMPORTANT]
> Filing charges fines and jails nobody. The tablet records them and calls `Open.OnCharges`, where your billing and jail scripts take over, see [Customization](./customization.md#fines-and-jail).

### Status

**Change Status** opens a panel with the choice Not Wanted or Wanted, a title (needed, up to `Config.Limits.title` characters) and a reason (optional, up to `Config.Limits.reason` characters). Every change is an entry of the Status History, also when the status stays the same, for example to add a new reason. A wanted person shows in the Wanted app.

### Licenses

**Remove Licence** shows the tiles of the licenses the person holds. Pick one or more and press **Take away**. Each license taken is an entry of the Status History, and the person gets a message while they are online (`Config.NotifyTarget.licenses`). The tablet only takes licenses away, it never gives them.

### Remark

A free note of the officers on the person, up to `Config.Limits.remark` characters. Officers with the `remark` rank edit it and press **Save**; an empty text removes it. Everyone else reads it.

### Mugshot

**Take photo** on the photo box points a camera at the face of the person and saves the picture as their mugshot. Rank `photo`. The person must be online and stand within `Config.Photos.distance` metres of the officer, and an officer waits `Config.Photos.cooldown` seconds between two photos. The button only shows while mugshots are set up, see [Mugshots](./configuration.md#mugshots).

### The two histories

| History | What it holds |
|---------|---------------|
| File History | Every closed file: number, date, officer, number of charges and the sum of the fines. The eye opens the file with every charge, the fines and the jail time. |
| Status History | Every status change (with title and reason) and every license taken away, newest first. The eye opens the entry. |

The two histories together show the 50 newest entries of a person.

## Vehicles

**Vehicle search** finds vehicles by plate or by `#ID`. On Qbox and QBCore it also finds them by model, for example "buffalo". Up to 30 vehicles show with name, `#ID`, plate, owner and status. It finds owned vehicles of the framework (`player_vehicles` of Qbox and QBCore, ESX's `owned_vehicles`, di_garage on standalone), and every plate the tablet already knows, for example one a speed camera set wanted.

The profile shows the vehicle's name, plate, `#ID`, colour, model, status and owner. A click on the owner opens their profile when the department has the Persons app. **Change Status** works as for a person: it is a police action, so it needs the rank `status` and the Persons app. The Vehicle History lists every status change. A vehicle profile also opens from the list of a person's vehicles.

## Wanted

Every wanted person and every wanted vehicle, in two lists, the latest change first (up to 100 each). A click opens the profile: a person with the Persons app, a vehicle with the Vehicles app.

## Laws

The penal code of `Config.Laws`: every law with its fine and jail time. A category above the list filters it; a second click shows every law again.

## Dispatch

The emergency calls of di_phone's Dispatch app. The app only shows while di_phone runs and the officer is a member of at least one of its dispatch services. When no app is left for an officer this way, for example a department whose only app is Dispatch while di_phone is stopped, the tablet does not open and tells them so.

The calls of one service show in three lists: Open, Accepted and Closed, the newest first. Each call shows the caller's name and number, the time, the text and who took it. A member of more than one service switches between them at the top.

| Button | What it does |
|--------|--------------|
| Accept | Takes an open call. Its "Taken by" shows the officer's name. |
| Route | Sets the waypoint to where the call came from. |
| Close | Closes an accepted call. An open call has to be accepted first. |

These are the same calls as in the app on the phone. A call accepted on a tablet is accepted on every phone and every tablet at once, and the other way round. New calls and changes show while the tablet is open. The calls live in di_phone: they are kept in memory for `Config.Dispatch.keepMinutes` (di_phone's config) and are gone after a restart of di_phone. Working on calls from the tablet needs no phone in the inventory.

## Employees

Every member of the officer's own job: name, rank, online or offline, on or off duty. Online members come first, then by rank, highest first. With the Persons app, a click on a member opens their profile.

Members who are offline come from the framework: the `players` table of Qbox and QBCore (the main job of a character) and ESX's `users` table. On standalone the list only holds members who are online.

## Ranks

Which key of `Config.Grades` guards which action:

| Key | Default | Guards |
|-----|---------|--------|
| `open` | 0 | Opening the tablet. Every request. Dispatch, Employees and Laws need nothing more. |
| `search` | 0 | Citizen search, vehicle search, profiles, a person's vehicles, history entries, the Wanted app. |
| `charges` | 0 | Adding charges to the open file. |
| `editCharges` | 2 | Withdrawing charges from the open file. |
| `closeFile` | 2 | Closing the open file. |
| `status` | 0 | Change Status of a person or a vehicle (only with the Persons app). |
| `licenses` | 2 | Remove Licence. |
| `photo` | 0 | Take photo. |
| `remark` | 0 | Writing the remark. |

`charges`, `editCharges`, `closeFile`, `status`, `licenses`, `photo` and `remark` are police actions: a department without the Persons app can do none of them, whatever its ranks. A department can set its own ranks with `grades`, see [Configuration](./configuration.md#ranks).
