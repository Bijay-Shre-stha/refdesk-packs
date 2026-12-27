# refdesk-packs

Ready-made documentation packs for [RefDesk](https://github.com/Bijay-Shre-stha/refdesk), a local documentation search for AI coding assistants.

RefDesk downloads these files itself, with `refdesk pack get <name>` or `refdesk sync`. Each RefDesk release has the size and SHA-256 of the packs it knows built in, and refuses any other file. Published files never change: an updated pack gets a new name.

## Whose documentation this is

The packs hold documentation written by other projects, which are not affiliated with RefDesk and don't endorse it. Each pack comes with a `.LICENSE.txt` file naming the site it was made from and the license text.

**Changes made:** pages were converted from HTML to plain Markdown, navigation and images were left out, repeated pages were removed, and the text was split into sections for search.

If you maintain one of these projects and want its pack changed or removed, please open an issue.
