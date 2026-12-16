# Spacesheep multiplayer

Private draft for review. No release has been published.

Build or debug real-time multiplayer in Spacesheep Worker spaces. Use for room joins, independent player movement, shared interactions, late joins, reconnects and host changes across clients.

[Read the skill](multiplayer-skill/SKILL.md)

To try it locally, copy the entire `multiplayer-skill` folder into your agent’s skills directory. Start a new session and invoke `$multiplayer-skill`.

## Review before release

Test against a deployed Spacesheep room with two clients and a third in a separate match. Check reconnects, host changes and room isolation. Local simulation covered pose timing at low frame rates. Deployed behavior still needs confirmation.
