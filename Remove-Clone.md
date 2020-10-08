When a clone needs to be removed, several actions need to be accomplished in the background.

The following command takes care of all the tasks involved:
	
```powershell
Remove-DcnClone -HostName SQLDB3 -Database DB1_C1
```

It’s possible to remove all the clones by using the parameter “-All”.
