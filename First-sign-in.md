# First sign-in

OST signs in with your Microsoft **work or school account**, the one you use
for Teams. It signs in the way Teams on the web does: Microsoft's own
sign-in page, shown inside OST's window.

1. Start OST (`ost-desktop`, or **OST** in your app launcher).
2. Microsoft's sign-in page appears. Pick your account, or **Use another
   account** and enter your e-mail address and password.

   ![Microsoft's sign-in page in OST](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/signin.png)

3. Complete your organization's second step if it has one (Microsoft
   Authenticator, a code, a security key).
4. OST opens on Chat. From now on it renews the sign-in by itself.

OST keeps its tokens in your system keyring (GNOME Keyring, KWallet or
another Secret Service), never in plain files unless you start it with
`OST_NO_KEYRING=1`. Embedded apps (Loop, Planner, Whiteboard and others) are
signed in through the same session, as in Teams.

## More accounts

Select your picture ▸ **Add another account** to sign in a second account.
Each account runs as its own profile in its own window; see
[[Configuration]].

## Signing out

Select your picture ▸ **Sign out**. OST forgets the account's tokens.

## The terminal client

`teams-cli login` uses Microsoft's device-code sign-in instead: it prints an
address and a code to enter in any browser. See
[[Terminal client|Terminal-client]].

## If sign-in fails

See [[Troubleshooting]]. If your organization allows only managed devices or
approved apps, Microsoft's page says so; only your IT admin can change that.
