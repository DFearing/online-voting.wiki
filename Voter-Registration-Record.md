# Voter Registration Record
**Message Format:** `GvPubKey(VtPubKey + RrPubKey(% + ShSec + %) + VtPrvKey(SchSec + RegCode)) `

`GvPubKey()` encrypts the entire message so that only the government can read it

`VtPubKey` is the Voter’s Public Key, it is used here as a public Id

`RrPubKey(% + SchSec + %)` Is the shared secret, with leading and trailing special characters, encrypted with the Registration Record Public Key. This allows the offline system to identify the registering voter and also serves as an exchange of the shared secret. The offline system can systematically decrypt this message with each stored `RrPrvKey`, once the decrypted text has the correct leading and trailing special characters, the system has identified the voter and can extract the `SchSec`.
`VtPrvKey(SchSec + RegCode)` is the shared secret and registration code digitally signed by the Voter’s Private Key. This lets the government know that `VtPubKey `and `VtPrvKey `are linked as well as verify the registration code.