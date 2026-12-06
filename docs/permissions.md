# Permissions

iForum uses the standard ImpressCMS group permission system. Every permission is granted **per user group** (including the *Anonymous* group), and the effective rights of a user are the union of the rights of all groups the user belongs to.

## Permission levels

Permissions exist at four levels. A user must pass every level that applies.

| Level | Where to set it | Purpose |
|---|---|---|
| Module access | System Admin → Modules → iForum (*Admin* / *Access* rights) | Controls who can open the module and see it in menus. |
| Category access | iForum admin → Permissions / Category manager | Controls who can see a category and the forums inside it. |
| Forum permissions | iForum admin → Permissions / Forum manager | Controls what a group can do in a specific forum. |
| Block access | System Admin → Blocks → *Visible to* | Controls who sees iForum blocks (recent topics, posts, authors). |

## Forum permissions

Set per forum and per group:

| Permission | Allows the group to… |
|---|---|
| **Can access** | See the forum in the forum list and open it. Without this, the forum is hidden entirely. |
| **Can View** | Read topics and posts in the forum. |
| **Can start new topics** | Create new topics. |
| **Can Reply** | Reply to existing topics. |
| **Can Edit** | Edit their own posts. |
| **Can Delete** | Delete their own posts. |
| **Can Add Poll** | Add a poll when starting a topic. |
| **Can Vote** | Vote in polls and rate topics. |
| **Can Attach** | Attach files to posts. |
| **Can Post without Approval** | Post immediately, bypassing moderation, in forums where posts need approval. |

Moderators are configured per forum in the forum manager and have additional rights (edit, delete, move, lock, approve) on top of these permissions.

### Typical setups

- **Public read-only forum**: give *Anonymous* **Can access** and **Can View** only. Visitors can read but not post.
- **Members' discussion forum**: give *Registered Users* access, view, start new topics, reply, edit and vote. Give *Anonymous* nothing.
- **Announcements**: give everyone access and view, but give only *Webmasters* or moderator groups the right to start new topics.
- **Private staff forum**: give access to a single group and nothing to others; the forum will not appear for other users.

## Setting permissions

### Per forum, by group

1. Go to **iForum admin → Permissions**.
2. Choose **Set permissions directly by group**.
3. Tick the permissions for each forum and group, then save.

The parent **category** must be ticked for the same group as its forums. If the category is not ticked, the forum permissions are silently not saved and the forum stays inaccessible to that group.

### Permission template

To avoid repeating the same settings for many forums:

1. Go to **iForum admin → Permissions → Set default permission template**.
2. Tick the permissions each group should receive and save the template.
3. Choose **Apply default permission**, select one or more forums, and apply.

Applying a template overwrites the existing permissions of the selected forums for the groups in the template.

### Forum manager

When you create a forum in the forum manager, the default template is applied to it. You can adjust a forum's permissions afterwards from its edit page (*Topic permissions for this Forum*).

## Category access

A new category is made accessible to all groups automatically. To restrict a category, edit its access in the category manager or the permission screen. A group without category access cannot see any forum in that category, regardless of forum permissions.

## Anonymous users

To let anonymous visitors **read** the forums:

1. Grant the *Anonymous* group **Can access** and **Can View** on each forum.
2. Make sure the parent category is also granted to *Anonymous*.
3. Make sure *Anonymous* has access to the iForum module.

If *Anonymous* has no accessible forums, visitors see an empty forum index, topic lists and "latest posts" pages remain empty, and the blocks do not appear. No topic titles are leaked.

Anonymous users cannot edit or delete posts, as these rights are tied to the author's account.

## Blocks

iForum blocks (recent topics, recent posts, top authors, forum list) follow two rules:

1. **Block visibility** is set in System Admin → Blocks under *Visible to*. A group that is not listed never sees the block.
2. **Content filtering**: a block only lists content from forums the current user may view. If the user has no view access to any forum (or to any of the forums selected in the block options), the block is not shown at all.

The block option *Forums* can limit a block to selected forums; those forums are still filtered by the user's permissions.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| A forum is missing for a group | The group lacks **Can access** on the forum, or lacks access to its category. |
| Group can see the forum but not read topics | **Can View** is not granted. |
| Permissions "do not save" in the admin form | The parent category was not ticked for the same group. |
| Anonymous users see a login prompt when posting | Anonymous has no **Can start new topics** / **Can Reply** (expected for read-only setups). |
| Block is empty or missing for a visitor | Block visibility excludes the group, or the user has no view access to the forums the block uses. |
| Posts stay invisible after posting | The forum requires approval and the group lacks **Can Post without Approval**; a moderator must approve them. |
