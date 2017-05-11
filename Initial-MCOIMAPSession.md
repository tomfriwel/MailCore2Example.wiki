```
MCOIMAPSession *imapSession = [[MCOIMAPSession alloc] init];
[imapSession setHostname:@"imap.example.com"];
[imapSession setPort:@"993"];
[imapSession setUsername:@"UserName"];
[imapSession setPassword:@"Password"];
[imapSession setConnectionType:MCOConnectionTypeTLS];
```