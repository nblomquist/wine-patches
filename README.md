# Wine Patches

> [!IMPORTANT]
> **These patches are AI-generated and intended for local use.**
> WineHQ [does not accept LLM-generated code](https://gitlab.winehq.org/winehq/winehq/-/wikis/home#no-llm-generated-code).
> See Wine’s [Developer FAQ](https://gitlab.winehq.org/wine/wine/-/wikis/Developer-FAQ#copyright-issues)
> and [Clean Room Guidelines](https://gitlab.winehq.org/wine/wine/-/wikis/Clean-Room-Guidelines).

Compatibility patches for [Wine](patches/wine/) and [Wine Mono](patches/mono/),
organized by the runtime they modify. The application notes below describe
where each fix was tested. Other applications that use the same Windows APIs
may benefit, but haven't been verified.

## Tested applications

| Application | Tested versions | Verified features |
| --- | --- | --- |
| [MailStore Home Portable](#mailstore-home-portable) | 26.4.0.24320 (32-bit), Wine 12.0-rc1, Wine Mono 11.3.0 | Archive creation, search, previews, Gmail archiving, export and copying reports |

### MailStore Home Portable

The following patches let MailStore Home run on Linux with Wine Mono instead
of Microsoft .NET Framework. They change Wine and Mono, leaving the application
and its bundled libraries intact.

| Symptom in MailStore | Patch | What changes |
| --- | --- | --- |
| Firebird reports `Wrong file for memory mapping` when creating an archive | [Wine 0001](patches/wine/0001-server-Return-device-paths-for-drive-backed-file-map.patch) | Returns the device path Firebird expects for a mapped file. |
| Quick Search or opening a folder crashes the application | [Wine 0002](patches/wine/0002-ieframe-Stop-activation-if-ShowObject-tears-down-the.patch) | Stops browser activation if the application removes the browser's host during `ShowObject`. |
| Email previews are blank | [Mono 0001](patches/mono/0001-dispatch-browser.patch) | Routes browser calls through COM `IDispatch` so WinForms can navigate and write HTML. |
| Google sign-in finishes but the token request times out | [Mono 0002](patches/mono/0002-http-response-context.patch) | Lets HTTP requests finish while the UI thread waits for the response. |
| Gmail IMAP fails during TLS 1.3 key derivation with `0xC00000BB` | [Wine 0003](patches/wine/0003-bcrypt-Implement-HMAC-key-derivation-for-shared-secr.patch) | Implements HMAC key derivation for shared secrets in `BCryptDeriveKey`. |
| TLS certificate handling crashes or rejects an elliptic-curve public key | [Mono 0003](patches/mono/0003-windows-certificate-handle.patch) | Provides native Windows certificate handles and validates certificate chains through CryptoAPI. |
| Gmail IMAP fails with `0xC000000D` when both TLS 1.2 and 1.3 are offered | [Wine 0004](patches/wine/0004-bcrypt-Accept-Curve25519-public-coordinates-with-pri.patch) | Accepts the exact public-only Curve25519 key format used by the Rebex capability check, despite its private-key header. |
| **Copy** in an archive report throws a COM exception | [Wine 0005](patches/wine/0005-mshtml-Recognize-SelectAll-in-IHTMLDocument2-execCom.patch) | Connects the HTML `SelectAll` command to Wine's existing handler so the report can be copied. |

**Runtime requirements:** The tested setup used Wine's WoW64 mode, Wine Gecko
2.47.4 (x86) and registered 32-bit MSHTML. Launch MailStore with
`WINE_MONO_HIDETYPES=1` so its bundled Rebex library uses Windows elliptic-curve
support. This setting and the TLS patches work together.

**Verification:** Tests covered importing and exporting EML files, searching
message bodies, rendering plain text and HTML, listing attachments and copying
report text. A live Gmail profile authenticated and archived messages. After
a restart, the same profile recognized existing messages and finished without
duplicates. An offline test confirmed that an untrusted certificate was rejected.

**Limits:** The COM fix was tested with the 32-bit runtime. Some complex HTML
previews can still hit unimplemented MSHTML methods.

## Applying the patches

Use clean source trees matching the versions above. From this repository's
root, set `WINE_SRC` to the Wine source root and `WINE_MONO_SRC` to the root
of the full Wine Mono source archive. The Mono patches target its `mono/`
subdirectory. Apply each series in numbered order before rebuilding.

```sh
git -C "$WINE_SRC" apply --check "$PWD"/patches/wine/*.patch
git -C "$WINE_MONO_SRC/mono" apply --check "$PWD"/patches/mono/*.patch

git -C "$WINE_SRC" apply "$PWD"/patches/wine/*.patch
git -C "$WINE_MONO_SRC/mono" apply "$PWD"/patches/mono/*.patch
```

For the tested Mono setup, rebuild the x86 native runtime, `mscorlib.dll`
and `System.dll` for Windows. Rebuilding Wine alone won't apply the Mono fixes.
