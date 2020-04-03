Pushes your local branch up to your remote.

Optionally, you may choose which ``remote`` and also set tracking.

## Usage

### Push to default remote

```powershell
GitPush
```

Replaces
```
git push
```

### Push to specified remote
```powershell
[MyBranch]> GitPush -r "private"
```

Replaces
```powershell
[MyBranch]> git push --progress "private" "MyBranch:MyBranch"
```

### Push and set Tracking
```powershell
GitPush -t
```

### Push to specified remote with tracking
```powershell
GitPush -r <REMOTE> -t
```

Replaces:
```
git push -u --progress "REMOTE" "BRANCH"
```
