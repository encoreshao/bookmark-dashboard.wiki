# How to create extensions for Chrome

## 1: update the version number in manifest.json

* manifest.json - Increase version number

## 2: generate release zip

1. mv ../pems/dashboards_for_bookmarks.pem key.pem
1. zip -r dashboards_for_bookmarks_vx_x_x.zip . -x .git -x .DS_Store
1. mv key.pem ../pems/dashboards_for_bookmarks.pem
1. mv dashboards_for_bookmarks_vx_x_x.zip ../packages

## 3: upload zip file to chrome store

1. go to Web Store
1. choose and upload dashboards_for_bookmarks_vx_x_x.zip
