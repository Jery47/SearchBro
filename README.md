# SearchBro

SearchBro is a Gmail-style advanced search panel for **Zimbra 10 Classic**. It
adds a funnel inside the Mail search pill, builds a normal Zimbra query, and
shows a native result preview while you type — including the matching
conversations, participants, dates and attachments.

This repository contains the **binary release archive only**. The Java
extension and zimlet sources are not published.

## Screenshots

### Search-bar preview

![SearchBro preview under the Zimbra search bar](images/search_interface_1.png)

### Advanced search panel

![SearchBro advanced search panel](images/search_interface_2.png)

## Features

- Funnel button inside the Mail search pill.
- Fields: **From, To, Subject, Has the words, Doesn't have, Size, Date within,
  Search in, Has attachment, Unread only**.
- Autocomplete on **From** and **To** from personal contacts and GAL, plus
  known addresses by domain.
- Subject suggestions from recent Inbox/Sent messages, normalised and cached.
- Native Zimbra look: `DwtMenu`, `DwtSimpleInput`, `ZButton` and the active
  skin, with no custom theme.
- Live preview of up to five conversations while typing, with an invisible
  prefix wildcard (`Alic` matches `Alice`).
- `Show more` loads five additional conversations on demand.
- Click a conversation to open it, or press Enter to run the full search.
- Works in Mail and Mail search results; hidden in Contacts, Calendar, Tasks
  and Briefcase.

## Requirements

- Zimbra 10 with the **Classic** web client and admin console.
- Root access on the Zimbra mailbox server.
- `zip` and `unzip` on the server.
- Outbound HTTPS access to `api.polar.sh`.
- A valid SearchBro license. A 7-day trial is available without a credit card:
  <https://buy.polar.sh/polar_cl_tuKM52FLVeOfCKOKPwBcm02wEomQCF0PvguMr3bFzBu>

## Installing

### 1. Download and install

```bash
wget https://github.com/Jery47/SearchBro/releases/download/v1.5.0/searchbro-1.5.0.tar.gz -O /tmp/searchbro-1.5.0.tar.gz
tar -xzf /tmp/searchbro-1.5.0.tar.gz -C /tmp
chmod +x /tmp/searchbro-1.5.0/install.sh
sudo /tmp/searchbro-1.5.0/install.sh
```

Or with `curl`:

```bash
curl -fL https://github.com/Jery47/SearchBro/releases/download/v1.5.0/searchbro-1.5.0.tar.gz -o /tmp/searchbro-1.5.0.tar.gz
tar -xzf /tmp/searchbro-1.5.0.tar.gz -C /tmp
chmod +x /tmp/searchbro-1.5.0/install.sh
sudo /tmp/searchbro-1.5.0/install.sh
```

The installer only installs files and LDAP zimlet entries. It does **not**
restart Zimbra, enable the zimlets, or grant them to a COS.

### 2. Restart Zimbra

```bash
su - zimbra -c "zmprov fc all"
su - zimbra -c "zmmailboxdctl restart"
```

### 3. Enable and grant the zimlets

Run as the `zimbra` user. Replace `<cos>` with the target Class of Service, for
example `default`:

```bash
su - zimbra
zmzimletctl enable searchbro
zmzimletctl acl searchbro <cos> grant

zmzimletctl enable searchbro_admin
zmzimletctl acl searchbro_admin <cos> grant
exit
```

The admin zimlet can also be granted from the admin console:
**Configuration > Class of Service > <cos> > Zimlets**.

### 4. Activate the license

1. Open the admin console.
2. Go to **Tools and Migration > SearchBro**.
3. Paste the license key and click **Activate**.

Until a valid license is active, only the admin License panel is usable and
SearchBro stays hidden in the web client.

### 5. Use SearchBro

- In the Mail web client, click the funnel in the search pill.
- Or type at least three characters in the search field to see the preview.
- A click opens a conversation; Enter runs the full search.
- `Show more` loads five more preview results.

## Upgrade

Install the new archive over the existing installation:

```bash
sudo ./install.sh
su - zimbra -c "zmprov fc all"
su - zimbra -c "zmmailboxdctl restart"
```

The configuration and license state in `/opt/zimbra/conf/searchbro` are
preserved.

## Uninstall

Remove the extension and zimlets while preserving configuration and license:

```bash
sudo ./install.sh -u
su - zimbra -c "zmmailboxdctl restart"
```

To also delete `polar.properties` and `license.properties`:

```bash
sudo ./install.sh -u --purge
```

## License

A 7-day test license is available without a credit card:

<https://buy.polar.sh/polar_cl_tuKM52FLVeOfCKOKPwBcm02wEomQCF0PvguMr3bFzBu>

Licensing is validated online through Polar. A 7-day local grace period applies
when Polar is temporarily unreachable. SearchBro does not include an offline
license bypass. The user-side gate is an interface lock validated by the
server; the admin service is restricted to global administrators and the
license key is never returned to the browser.

## Support

- GitHub: <https://github.com/Jery47>
- Email: <jery47_1@proton.me>

See the `README.md` inside the release archive for the full installation,
licensing, testing and troubleshooting documentation.
