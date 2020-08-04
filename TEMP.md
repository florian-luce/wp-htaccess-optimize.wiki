import sys
print sys.argv[1]



#!/bin/bash

## script.sh Param1 Param2
## $1 $2

clientId='1vtvt3hdslpm6um3t4gb54w0xkhsm9';
if [ -n "$1" ]; then
        clientId=$1;
fi


clientSecret='l5vp7kmwbizveb0r9gjqlsd3q9r827';
if [ -n "$2" ]; then
       clientSecret=$2;
fi


if [ -n "$3" ]; then
        accessToken=$3;
else
        # First call -> get OAuth2 token
        accessToken=$(curl -X POST "https://id.twitch.tv/oauth2/token?client_id=$clientId&client_secret=$clientSecret&grant_type=client_credentials" | jq '.access_token');
        echo $accessToken;
fi

# Second call -> Get Live values
viewerCount=$(curl --location --request GET 'https://api.twitch.tv/helix/streams?user_login=aquaroomlive' -H "client-id: $clientId" -H "Authorization: Bearer $accessToken" | jq '.data[].viewer_count');

echo $viewerCount;






