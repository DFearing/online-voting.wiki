# Voter Registration Record
**Message Format:** 
`'Register' + VtPubKey + GvPrvKey('Register' + VtPubKey) + GvPubKey(RrPrivKey(RrPubKey))`
or
`'Revoke' + VtPubKey + GvPrvKey('Revoke' + VtPubKey) + GvPubKey(RrPrivKey(RrPubKey))`