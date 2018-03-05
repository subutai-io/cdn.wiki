Obtain template info by name `../info?name=master`


This REST has mandatory parameter `name`
and optional parameter `owner` and `token`
so we have these combinations (*if optional parameter is missing or empty or invalid then it must be considered missing*): (edited)
1) name (e.g `/info?name=master`)
2) name + owner (e.g. `/info?name=master&owner={owner}`)
3) name + token (e.g. `/info?name=master&token={token}`)
4) name + owner + token (e.g. `/info?name=master&owner={owner}&token={token}`) (edited)
and this logic that must be implemented :
1) CDN searches template only within verified templates (owner Jenkins/Subutai)
2) CDN searchers template only within the specified owner's templates
4) the same as #2
3) needs special treatment:

a) if token is valid (not empty, not missing, and gets authed successfully) then CDN must use token's user as owner and search using template name and user as owner (thus it searches within the authed user own templates) 
if it does not find then it searches within verified templates

b) in case of invalid token it searches within verified templates (edited)