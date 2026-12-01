# CLI device sign-in

Use a standalone page with the app's sign-in flow. Use `Field`, `Input`,
`Button` and `Alert` from UI Kit.

1. Ask for the code shown in the terminal. Give the field a visible label and
   show the expected format, such as `ABCD-EFGH`.
2. After lookup, show the app, device name, signed-in account and requested
   permissions. Ask the user to confirm that the code matches the terminal.
3. Offer **Allow** and **Deny** as separate actions. Submit the chosen action
   once and show an in-progress state while it is pending.
4. On success, say **Return to the terminal**. If the code expired, ask the
   user to start sign-in again. On denial, confirm that access was denied.

Keep errors near the code field and announce status changes with an accessible
alert. Test keyboard entry, confirmation, denial and expiration.

See the [CLI checklist](https://github.com/nguyenhuy158/kit/blob/main/docs/CLI-CHECKLIST.md)
for the server and CLI contract.
