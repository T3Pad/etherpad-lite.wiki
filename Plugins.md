# T3Pad - Plugins for Etherpad-Lite

Go to ->> [Home](https://github.com/T3Pad/etherpad-lite/wiki/Home) | [Index](https://github.com/T3Pad/etherpad-lite/wiki/Home#Index) |  [Plugins](https://github.com/T3Pad/etherpad-lite/wiki/Plugins)

In the Etherpad Universe, we have lots of plugins available and it is often hard to figure out which one still gets maintained, which hang up the etherpad, which have absolute paths and won't work on subdirectories, and and and ... Here we try to list those we can recommend and also those which might break your complete installation.

## A. Preparation for the Etherpad-Lite Installation
1. Load NPM 14.x `curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -`
1. Install Nodejs `sudo apt install -y nodejs`
1. Create a folder `mkdir /opt/etherpad`
1. Create a user `

## B. Installation of Etherpad-Lite and its Plugins
Assuming that you have created already a folder, user, and group called "etherpad" who owns all etherpad folders and files.

1. `cd /opt/etherpad`
1. `su etherpad`
1. `git clone --branch master git://github.com/ether/etherpad-lite.git`
1. `src/bin/installDeps.sh` (not needed when you start with `src/bin/run.sh`)
1. `src/bin/run.sh` (You shouldn't start Etherpad as root!)
   - Please type 'Etherpad rocks my socks' (or restart with the '--root'
argument) if you still want to start it as root:

## C. Basic Etherpad-Lite Install

* 
  -
  -
  -
  -

*  
  -
  -
  -
  -

## D. Recommended Etherpad-Lite Plugins
Run the following command in your Etherpad folder to get all of the features
### Etherpad Full Install as shown [here](https://github.com/ether/etherpad-lite#installation)
`npm install --no-save --legacy-peer-deps ep_headings2 ep_markdown ep_comments_page ep_align ep_font_color ep_webrtc ep_embedded_hyperlinks2`

* ep_align
* ep_comments_page
* ep_embedded_hyperlinks2
* ep_font_color
* ep_markdown
* ep_webrtc

* ep_comments_page
  - 
  - 
  - Adds comments on the sidebar and links them to the text. For no-skin use ep_page_view.
  - https://npmjs.org/package/ep_comments_page - Try Out Link not working!
  - 

* ep_embedded_hyperlinks2
  - 
  - 
  - Adds hyperlinks to etherpad
  - https://npmjs.org/package/ep_embedded_hyperlinks2 - Try Out Link not working!
  - 

* ep_font_color
  - 
  - 
  - Apply colors to fonts
  - https://npmjs.org/package/ep_font_color - Try Out Link not working!
  - 

* ep_headings2
  - 
  - 
  - 
  - Adds heading support to Etherpad Lite. Includes improved support for export, i18n, etc.
  - https://npmjs.org/package/ep_headings2 - Try Out Link not working!
  - 

* ep_markdown
  - 
  - 
  - Edit and Export as Markdown in Etherpad
  - https://npmjs.org/package/ep_markdown - Try Out Link not working!
  - 

* ep_webrtc
  - 
  - 
  - WebRTC based audio/video chat to Etherpad
  - https://npmjs.org/package/ep_webrtc - Try Out Link not working!
  - 

## E. Working Etherpad-Lite Plugins

* ep_comments_page
  - 
  - 
  - Adds comments on the sidebar and links them to the text. For no-skin use ep_page_view.
  - https://npmjs.org/package/ep_comments_page - Try Out Link not working!
  - 

* ep_embedded_hyperlinks2
  - 
  - 
  - Adds hyperlinks to etherpad
  - https://npmjs.org/package/ep_embedded_hyperlinks2 - Try Out Link not working!
  - 

* ep_font_color
  - 
  - 
  - Apply colors to fonts
  - https://npmjs.org/package/ep_font_color - Try Out Link not working!
  - 

* ep_headings2
  - 
  - 
  - 
  - Adds heading support to Etherpad Lite. Includes improved support for export, i18n, etc.
  - https://npmjs.org/package/ep_headings2 - Try Out Link not working!
  - 

* ep_markdown
  - 
  - 
  - Edit and Export as Markdown in Etherpad
  - https://npmjs.org/package/ep_markdown - Try Out Link not working!
  - 

* ep_webrtc
  - 
  - 
  - WebRTC based audio/video chat to Etherpad
  - https://npmjs.org/package/ep_webrtc - Try Out Link not working!
  - 

* 
  - 
  - 
  - 
  - 
  - 

*  
  - 
  - 
  - 
  - 
  - 

## F. Etherpad-Lite Plugins with Incompatible License

Some plugins have an "All rights reserved" or "no License" or proprietary or another incompatible License to AGPL3/GPL3/GPL2/LGPL3 and therefore can't be used properly in an existing Open Source Project.

* ep_allmende (No License - All Rights Reserved!) - blocking and not working!
  - 
  - `` 
  - 
  - NPM: https://www.npmjs.com/package/ep_allmende 
  - GIT: https://framagit.org/almereyda/ep_allmende
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* 
  - 
  - 
  - 
  - 
  - 

*  
  - 
  - 
  - 
  - 
  - 

## G. Etherpad-Lite Plugins -> 404 Error

Plugins where their git repository is causing a 404 and might not load or hang up your site 

* ep_dividing_lin
  - 
  - ``
  -  
  - NPM: https://www.npmjs.com/package/ep_dividing_line - 404
  - GIT: https://github.com/Melody-wu/ep_dividing_line - 404
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ep_ice_hyperlinks 
  - 
  - ``
  - 
  - 
  - GIT: https://github.com/Melody-wu/ep_ice_hyperlinks - 404
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ep_ice_image_upload
  - 
  - `` 
  - 
  - 
  - GIT: https://github.com/Melody-wu/ep_ice_image_upload - 404
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ep_ice_insert
  - 
  - `` 
  - 
  - 
  - GIT: https://github.com/Melody-wu/ep_ice_insert - 404
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ep_ice_tables
  - 
  - `` 
  - 
  - 
  - GIT: https://github.com/Melody-wu/ep_ice_tables - 404
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ep_imageconvert
  - 
  - `` 
  - 
  - 
  - GIT: https://github.com/JohnMcLear/ep_imageconvert - 404 - hanging up the complete site!
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

## H. Etherpad-Lite Plugins -> empty repository
Plugins where their git repository is showing an empty repository and might not load or hang up your site 

* ep_ice_font_color
  - 
  - ``
  - 
  - NPM: 
  - GIT: https://github.com/Melody-wu/ep_ice_font_color - This repository is empty.
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ep_ice_font_size
  - 
  - `` 
  - 
  - NPM:
  - GIT: https://github.com/Melody-wu/ep_ice_font_size - This repository is empty.
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ep_ice_headings
  - 
  - `` 
  - 
  - NPM
  - GIT: https://github.com/Melody-wu/ep_ice_headings - This repository is empty
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

## I. Outdated Etherpad-Lite Plugins -> Unmaintained Etherpad-Lite Plugins

* ep_adminpads
  - 
  - `` 
  - https://www.npmjs.com/package/ep_adminpads
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative:  

## J. Not T3Pad Tested Plugins (we will add those to one of the categories as soon as we have tested those in a full install)


* aa_file_menu_toolbar	
  - 
  - ``
  - File / Menu style toolbar
  - NPM: https://npmjs.org/package/ep_aa_file_menu_toolbar
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* adminpads		
  - 
  - ``
  - Gives the ability to list and administrate all pads on admin page
  - NPM: https://npmjs.org/package/ep_adminpads
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it:  
  - Alternative:


* adminpads2		
  - 
  - `` 
  - Etherpad plugin to list and delete pads in /admin.
  - NPM: https://npmjs.org/package/ep_adminpads2
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it:  
  - Alternative:

* align		
  - 
  - `` 
  - Etherpad plugin to set left, center, right, or full justification for a paragraph
  - NPM: https://npmjs.org/package/ep_align
  - GIT: github.com/ether/ep_align
  - Readme: 
  - License:  
  - Author: 
  - Try it:  
  - Alternative:

* allmende		
  -
  - 
  - Allmende theme for Etherpad
  - NPM: https://npmjs.org/package/ep_allmende
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative:

* announce		
  - 
  - ``
  - Plays a chime when other users join on Etherpad
  - NPM: https://npmjs.org/package/ep_announce
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative:

* auth_author			
  - 
  - ``
  - Hooks into etherpad-lite authentication and gives users the same authorId each time they log in.
  - NPM: https://npmjs.org/package/ep_auth_author
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative:

* auth_citizenos			
  - 
  - ``
  - CitizenOS authentication and authorization plugin for Etherpad-Lite (https://github.com/ether/etherpad-lite)
  - NPM: https://npmjs.org/package/ep_auth_citizenos
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative:

* auth_session			
  - 
  - ``
  - Provides a route that authenticates the user with the provided sessionID parameter and redirects to the given padName
  - NPM: https://npmjs.org/package/ep_auth_session
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative:

* auth_session_extended			
  - 
  -
  - Provides a route that authenticates the user with the provided sessionID parameter and redirects to the given padName, accepting a bunch of additional parameters
  - NPM: https://npmjs.org/package/ep_auth_session_extended
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative:

* auth_session_relative			
  - 
  - ``
  - Provides a route that authenticates the user with the provided sessionID parameter and redirects to the given padName
  - NPM: https://npmjs.org/package/ep_auth_session_relative
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative:

* auth_session_same_site			
  - 
  - ``
  - Provides a route that authenticates the user with the provided sessionID parameter and redirects to the given padName. Provide SameSite=None
  - NPM: https://npmjs.org/package/ep_auth_session_same_site
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative:

* auth_session_samesite_none			
  - 
  - ``
  - Using samesite none. Provides a route that authenticates the user with the provided sessionID parameter and * redirects to the given padName
  - NPM: https://npmjs.org/package/ep_auth_session_samesite_none
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative:

* auth_session_samesite_none_more_params			
  - 
  - ``
  - Using samesite none. Provides a route that authenticates the user with the provided sessionID parameter and redirects to the given padName
  - NPM: https://npmjs.org/package/ep_auth_session_samesite_none_more_params
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative:

* authentication			
  - 
  - ``
  - user mechnism replace of Etherpad user id that used socket id
  - NPM: https://npmjs.org/package/ep_authentication
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* author_follow			
  - 
  - ``
  - Follow an Authors contributions to a Pad
  - NPM: https://npmjs.org/package/ep_author_follow
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* author_hover			
  - 
  -
  - Adds author names to span titles (shows on hover), works as authors change their name. Hover includes author color and fast switching between author spans. Hat tip to Martyn York for the initial work on this.
  - NPM: https://npmjs.org/package/ep_author_hover
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* author_line			
  - 
  - ``
  - Replaces line numbers with author names
  - NPM: https://npmjs.org/package/ep_author_line
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* author_neat2			
  - 
  - ``
  - Etherpad plugin that uses colored underlines instead of colored backgrounds to indicate authorship.
  - NPM: https://npmjs.org/package/ep_author_neat2
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* authornames			
  - 
  - ``
  - Adds author names to span titles (shows on hover) in etherpad-lite
  - NPM: https://npmjs.org/package/ep_authornames
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* authorship_toggle			
  - 
  - ``
  - Toggle authorship colors on and off.
  - NPM: https://npmjs.org/package/ep_authorship_toggle
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* back_button			
  - 
  - ``
  - Navigate back to the main page
  - NPM: https://npmjs.org/package/ep_back_button
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* better_pdf_export			
  - 
  - ``
  - DO NOT USE THIS PLUGIN
  - NPM: https://npmjs.org/package/ep_better_pdf_export
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* bookmark			
  - 
  - ``
  - Etherpad plugin for users to save a list of bookmarks of their visited pads locally in the browser's local storage
  - NPM: https://npmjs.org/package/ep_bookmark
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* bottom_chat_bar			
  - 
  - ``
  - bottom chat and always open, also timestamp dock to left
  - NPM: https://npmjs.org/package/ep_bottom_chat_bar
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* button_link			
  - 
  - ``
  - Adds a button to the toolbar that links out to a new window
  - NPM: https://npmjs.org/package/ep_button_link
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* catalog			
  - 
  - ``
  - Add catalog to etherpad
  - NPM: https://npmjs.org/package/ep_catalog
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* chat_always_on_screen_and_tokbox_link			
  - 
  - ``
  - Chat on screen and link to tokbox based on URL param
  - NPM: https://npmjs.org/package/ep_chat_always_on_screen_and_tokbox_link
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* clear_authorship_no_prompt			
  - 
  - ``
  - Supresses the clear authorship prompt
  - NPM: https://npmjs.org/package/ep_clear_authorship_no_prompt
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* clear_formatting			
  - 
  - ``
  - Clear formatting on a selection, this plugin requires the file menu
  - NPM: https://npmjs.org/package/ep_clear_formatting
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* cloudron			
  - 
  - ``
  - Authenticate users against your Cloudron on Etherpad lite
  - NPM: https://npmjs.org/package/ep_cloudron
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* code_formatting			
  - 
  - ``
  - Allows formatting inline text as "code".
  - NPM: https://npmjs.org/package/ep_code_formatting
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* codepad			
  - 
  - ``
  - Turn etherpad into a realtime collaborative development environment
  - NPM: https://npmjs.org/package/ep_codepad
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* colibris_full_width			
  - 
  - ``
  - Allow full-width pages with colibris skin
  - NPM: https://npmjs.org/package/ep_colibris_full_width
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* comments_page			
  - 
  - ``
  - Adds comments on sidebar and link it to the text. For no-skin use ep_page_view.
  - NPM: https://npmjs.org/package/ep_comments_page
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* comments_page_short_edition			
  - 
  - ``
  - Adds comments on sidebar and link it to the text. For no-skin use ep_page_view.
  - NPM: https://npmjs.org/package/ep_comments_page_short_edition
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* convert			
  - 
  - ``
  - etherpad-lite API for direct abyword/soffice import/export
  - NPM: https://npmjs.org/package/ep_convert
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* convert_to_html			
  - 
  - ``
  - etherpad-lite API for convert to html
  - NPM: https://npmjs.org/package/ep_convert_to_html
  - GIT: https://npmjs.org/package/ep_convert
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* copy_paste_select_all			
  - 
  - ``
  - Add support to do Copy, Paste, Select All and Find and Replace, this plugin requires the file menu
  - NPM: https://npmjs.org/package/ep_copy_paste_select_all
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* countable			
  - 
  - ``
  - Displays paragraphs, sentences, words and characters counts.
  - NPM: https://npmjs.org/package/ep_countable
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* cursortrace			
  - 
  - ``
  - Show cursor/caret movements of other users in real time
  - NPM: https://npmjs.org/package/ep_cursortrace
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* custom_header_message			
  - 
  - ``
  - show a custom message in pad page header
  - NPM: https://npmjs.org/package/ep_custom_header_message
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* custom_inline_toolbar			
  - 
  - ``
  - Adds custom inline toolbar support to a Pad
  - NPM: https://npmjs.org/package/ep_custom_inline_toolbar
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* custom_styles			
  - 
  - ``
  - Define custom styles and then apply them to a pad
  - NPM: https://npmjs.org/package/ep_custom_styles
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* define			
  - 
  - ``
  - Define and Research Words
  - NPM: https://npmjs.org/package/ep_define
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* delete_after_delay			
  - 
  - ``
  - Automatically deletes pads after a configured delay
  - NPM: https://npmjs.org/package/ep_delete_after_delay
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* delete_empty_pads			
  - 
  - ``
  - Delete pads which were never edited [DO NOT UPGRADE IF Etherpad < 1.8.0]
  - NPM: https://npmjs.org/package/ep_delete_empty_pads
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* desktop_notifications			
  - 
  - ``
  - Receive chat desktop notifications
  - NPM: https://npmjs.org/package/ep_desktop_notifications
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* disable_change_author_name			
  - 
  - ``
  - A plugin to stop users from being able to change their names
  - NPM: https://npmjs.org/package/ep_disable_change_author_name
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* disable_chat			
  - 
  - ``
  - Disable Chat in Etherpad
  - NPM: https://npmjs.org/package/ep_disable_chat
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* disable_drag_and_drop			
  - 
  - ``
  - Disable Drag and Drop in Etherpad
  - NPM: https://npmjs.org/package/ep_disable_drag_and_drop
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* disable_error_messages			
  - 
  - ``
  - Disable Error messages to clients in Etherpad
  - NPM: https://npmjs.org/package/ep_disable_error_messages
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* disable_reset_authorship_colours			
  - 
  - ``
  - Disable The reset authorship colours button
  - NPM: https://npmjs.org/package/ep_disable_reset_authorship_colours
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* dividing_line			
  - 
  - ``
  - insert dividingline
  - NPM: https://npmjs.org/package/ep_dividing_line
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* drag-and-drop			
  - 
  - ``
  - Disable Drag and Drop in Etherpad
  - NPM: https://npmjs.org/package/ep_drag-and-drop
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* email_notifications			
  - 
  - ``
  - Subscribe to a pad and receive an email when someone edits your pad
  - NPM: https://npmjs.org/package/ep_email_notifications
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* embed_floating_toolbar			
  - 
  - ``
  - An Etherpad Lite plugin that enables floating toolbar & messages even when embedded and the frame height is always set to fit content (using ep_resize plugin https://github.com/tiblu/ep_resize).
* embedded_hyperlinks			
  - 
  - ``
  - ep_embedded_hyperlinks
  - NPM: https://npmjs.org/package/ep_embedded_hyperlinks
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* embedded_hyperlinks2			
  - 
  - ``
  - Adds hyperlinks to etherpad
  - NPM: https://npmjs.org/package/ep_embedded_hyperlinks2
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* embedmedia			
  - 
  - ``
  - Embed media (youtube, vimeo etc)
  - NPM: https://npmjs.org/package/ep_embedmedia
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ether-o-meter	
  - 
  - `` 
  - Display metrics. On /metrics. For etherpad. With swag.
  - NPM: https://npmjs.org/package/ep_ether-o-meter
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* export_authors			
  - 
  - ``
  - Etherpad plugin to add author information to the html export
  - NPM: https://npmjs.org/package/ep_export_authors
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* extend_settings			
  - 
  - ``
  - Use an additional settings file so you can commit the main setttings.json but keep an additional file with passwords etc  uncommited
  - NPM: https://npmjs.org/package/ep_extend_settings
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* fileupload			
  - 
  - ``
  - File upload
  - NPM: https://npmjs.org/package/ep_fileupload
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* fileupload_aws			
  - 
  - ``
  - File upload (for AWS S3)
  - NPM: https://npmjs.org/package/ep_fileupload_aws
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* font_color			
  - 
  - ``
  - Apply colors to fonts
  - NPM: https://npmjs.org/package/ep_font_color
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* font_family			
  - 
  -
  - Add support for different Fonts
  - NPM: font_family
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* font_size			
  - 
  -
  - Apply sizes to fonts
  - NPM: https://npmjs.org/package/ep_font_size
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* font_size2			
  - 
  -
  - Add support for Font Sizes
  - NPM: https://npmjs.org/package/ep_font_size2
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* font_size_citizenos			
  - 
  - ``
  - Add support for Font Sizes
  - NPM: https://npmjs.org/package/ep_font_size_citizenos
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* foot_note			
  - 
  - ``
  - Foot Note plugin for Etherpad-Lite (https://etherpad.org/)
  - NPM: https://npmjs.org/package/ep_foot_note
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* framasoft			
  - 
  - ``
  - Add framasoft navbar to Etherpad
  - NPM: https://npmjs.org/package/ep_framasoft
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* full_hyperlinks			
  - 
  - ``
  - etherpad plugin ep_full_hyperlink hyperlink
  - NPM: https://npmjs.org/package/ep_full_hyperlinks
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* git_commit_saved_revision			
  - 
  - ``
  - Hooks on Saved Revision calls, designed to git commit a pad text when a user clicks Saved Revision Star
  - NPM: https://npmjs.org/package/ep_git_commit_saved_revision
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* hash_auth			
  - 
  - ``
  - Allow the use of hashed passwords in etherpad-lite.
  - NPM: https://npmjs.org/package/ep_hash_auth
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* headerauth			
  - 
  - ``
  - Etherpad plugin to use a reverse proxy's HTTP headers for authentication.
  - NPM: https://npmjs.org/package/ep_headerauth
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* headings2			
  - 
  - ``
  - Adds heading support to Etherpad Lite. Includes improved suppot for export, i18n etc.
  - NPM: https://npmjs.org/package/ep_headings2
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* health_check				
  - 
  - ``
  - Health check middleware for Etherpad
  - NPM: https://npmjs.org/package/ep_health_check
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* helmet			
  - 
  - ``
  - Adds Security headers to Etherpad Express responses, including CSP(content security policy), and x-frame-origin, useful for if you embed Etherpad in an iFrame
  - NPM: https://npmjs.org/package/ep_helmet
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* help_bubbles			
  - 
  - ``
  - Help bubbles for Etherpad Lite
  - NPM: https://npmjs.org/package/ep_help_bubbles
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* hide_line_numbers			
  - 
  - ``
  - Don't show line numbers by default
  - NPM: https://npmjs.org/package/ep_hide_line_numbers
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* hide_referrer			
  - 
  - ``
  - Don't pass the referring URL to third parties. This handles the security/privacy issue where you don't want the third party * service to know your pad URL. Improves Privacy.
  - NPM: https://npmjs.org/package/ep_hide_referrer
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* httpauth_author			
  - 
  - ``
  - Hooks into etherpad-lite authentication and gives users the same authorId each time they log in.
  - NPM: https://npmjs.org/package/ep_httpauth_author
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* hyperwrite_dev			
  - 
  - ``
  - Add hyperwrite support to etherpad
  - NPM: https://npmjs.org/package/ep_hyperwrite_dev
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ice_font_color			
  - 
  - ``
  - Apply color to fonts
  - NPM: https://npmjs.org/package/ep_ice_font_color
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ice_font_size			
  - 
  - ``
  - Apply sizes to fonts
  - NPM: https://npmjs.org/package/ep_ice_font_size
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ice_headings			
  - 
  - ``
  - Adds headings support to Etherpad-lite
  - NPM: https://npmjs.org/package/ep_ice_headings
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ice_hyperlinks			
  - 
  - ``
  - insert hyperlinks
  - NPM: https://npmjs.org/package/ep_ice_hyperlinks
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ice_image_upload			
  - 
  - ``
  - insert image
  - NPM: https://npmjs.org/package/ep_ice_image_upload 
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ice_insert			
  - 
  - ``
  - merge plugins
  - NPM: https://npmjs.org/package/ep_ice_insert
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ice_tables			
  - 
  - ``
  - Insert table
  - NPM: https://npmjs.org/package/ep_ice_tables
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* idea_review			
  - 
  - ``
  - Authenticating Etherpad-Lite pads using OpenID Connect
  - NPM: https://npmjs.org/package/ep_idea_review
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* image_upload			
  - 
  - ``
  - Add images to etherpad
  - NPM: https://npmjs.org/package/ep_image_upload
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* imageconvert			
  - 
  - ``
  - Convert and cut images on the fly for download
  - NPM: https://npmjs.org/package/ep_imageconvert
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* infini			
  - 
  - ``
  - Infini theme for Etherpad
  - NPM: https://npmjs.org/package/ep_infini
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* inline_toolbar			
  - 
  - ``
  - Adds inline toolbar support to a Pad
  - NPM: https://npmjs.org/package/ep_inline_toolbar
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* inline_voting			
  - 
  - ``
  - Adds option to create votings on parts of text
  - NPM: https://npmjs.org/package/ep_inline_voting
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* insert_media			
  - 
  - ``
  - Embed media (youtube, vimeo etc)
  - NPM: https://npmjs.org/package/ep_insert_media
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* invite_via_email			
  - 
  - ``
  - Invite a user to a pad on Etherpad
  - NPM: https://npmjs.org/package/ep_invite_via_email
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* irc			
  - 
  - ``
  - Adds an embedded Freenode Web chat client and autojoins to #Etherpad and #Etherpad-Lite-Dev channels
  - NPM: https://npmjs.org/package/ep_irc
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* jwt			
  - 
  - ``
  - etherpad-lite jwt authenticate/authorize
  - NPM: https://npmjs.org/package/ep_jwt
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* kaput			
  - 
  - ``
  - Ach Nay! A plugin designed to break Etherpad and make Etherpad gebrokt/kaput/fubared/b0rked<script src='alert(true)'></script>>foo
  - NPM: https://npmjs.org/package/ep_kaput
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* ldapauth			
  - 
  - ``
  - Hooks into etherpad lite auth to provide LDAP authentication.
  - NPM: https://npmjs.org/package/ep_ldapauth
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* limit_maximum_number_of_users_on_pad			
  - 
  - ``
  - Limit maximum number of users on a pad
  - NPM: https://npmjs.org/package/ep_limit_maximum_number_of_users_on_pad
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* line_spacing			
  - 
  - ``
  - Apply line spacing
  - NPM: https://npmjs.org/package/ep_line_spacing
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* linkify2			
  - 
  - ``
  - Adds internal links to etherpad lite. To create internal links use [[example]] style formatting
  - NPM: https://npmjs.org/package/ep_linkify2
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* linote_markdown			
  - 
  - ``
  - Custom LiNote Markdown
  - NPM: https://npmjs.org/package/ep_linote_markdown
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* list_pads			
  - 
  - ``
  - List Pads on the Index Page
  - NPM: https://npmjs.org/package/ep_list_pads
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* loading_message			
  - 
  - ``
  - Show a loading helpful message
  - NPM: https://npmjs.org/package/ep_loading_message
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* log_auth_failure_ip			
  - 
  - ``
  - Extends etherpad-lite logging to log ip address if authentication failed
  - NPM: https://npmjs.org/package/ep_log_auth_failure_ip
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* maadix			
  - 
  - ``
  - With the maadix plugin it's possible to create private pads in groups and invite users. It's a User-Management System. It allows User to register (otional), authenticate, to create groups and to create pads in groups.
  - NPM: https://npmjs.org/package/ep_maadix
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* mammoth			
  - 
  - ``
  - Support for improved import of microsoft word doc and docx documents
  - NPM: https://npmjs.org/package/ep_mammoth
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* markdown			
  - 
  - ``
  - Edit and Export as Markdown in Etherpad
  - NPM: https://npmjs.org/package/ep_markdown
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* mathjax			
  - 
  - ``
  - Show LaTeX STylee Math formulas powered by CodeCog NOT Mathjax
  - NPM: https://npmjs.org/package/ep_mathjax
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* mediawiki			
  - 
  - ``
  - Edit and Export as mediawiki in Etherpad
  - NPM: https://npmjs.org/package/ep_mediawiki
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* message_all			
  - 
  - ``
  - Use the Etherpad admin backend to send a message to all connected users
  - NPM: https://npmjs.org/package/ep_message_all
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* metrics			
  - 
  - ``
  - Console Logs the Etherpad Stats / Metrics
  - NPM: https://npmjs.org/package/ep_metrics
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* monospace_default			
  - 
  - ``
  - DO NOT USE THIS: Make the font default to Monospace in Etherpad Lite
  - NPM: https://npmjs.org/package/ep_monospace_default
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* mypads			
  - 
  - ``
  - Groups and private pads for etherpad
  - NPM: https://npmjs.org/package/ep_mypads
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* new_pad			
  - 
  - ``
  - Etherpad lite plugin to create a REALLY new pad (using PRNG) on server-side. Open https://example.com/randomPad to use it.
  - NPM: https://npmjs.org/package/ep_new_pad
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* oar			
  - 
  - ``
  - etherpad-lite OAR drafting helpers
  - NPM: https://npmjs.org/package/ep_oar
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* oauth			
  - 
  - ``
  - Oauth2 authentication for Etherpad
  - NPM: https://npmjs.org/package/ep_oauth
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* offline_edit			
  - 
  - ``
  - View your pad data even if you are disconnected from the Internets
  - NPM: https://npmjs.org/package/ep_offline_edit
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* openid_connect			
  - 
  - ``
  - Etherpad plugin to authenticate users against an OpenID Connect provider.
  - NPM: https://npmjs.org/package/ep_openid_connect
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* pad-lister			
  - 
  - ``
  - Provides a separate list with pads, ordered by last edit.
  - NPM: https://npmjs.org/package/ep_pad-lister
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* pad_activity_nofication_in_title		
  - 
  - ``
  - in pad title when an edit event has happened that you might not have seen
  - NPM: https://npmjs.org/package/ep_pad_activity_nofication_in_title
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* pad_overview			
  - 
  - ``
  - Provides an overview of all pads on an etherpad instance.
  - NPM: https://npmjs.org/package/ep_pad_overview
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* pad_title			
  - 
  - ``
  - Set the pad title to a static string
  - NPM: https://npmjs.org/package/ep_pad_title
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* padlist2			
  - 
  - ``
  - Etherpad plugin to display a list of pads.
  - NPM: https://npmjs.org/package/ep_padlist2
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* pads_stats			
  - 
  - ``
  - Adds an url to get some stats about the Etherpad instance
  - NPM: https://npmjs.org/package/ep_pads_stats
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* padwoman_button			
  - 
  - ``
  - Adds a button to the toolbar that links out to padwoman
  - NPM: https://npmjs.org/package/ep_padwoman_button
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* password_change			
  - 
  - ``
  - ep_password_change ================== This plugin is an extension to the ep_hash_auth plugin (https://github.com/ether/ep_hash_auth) provides the functionality to change the password of user works only when ep_hash_auth is used with * file-based storing
  - NPM: https://npmjs.org/package/ep_password_change
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* performance_test_hooks			
  - 
  - ``
  - Etherpad plugin to show performance stats in /stats url
  - NPM: https://npmjs.org/package/ep_performance_test_hooks
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* plantuml			
  - 
  - ``
  - Turns Pad contents into Plantuml rendered image
  - NPM: https://npmjs.org/package/ep_plantuml
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* pomerium			
  - 
  - ``
  - Etherpad authentication using the Pomerium midleware
  - NPM: https://npmjs.org/package/ep_pomerium
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* post_data			
  - 
  - ``
  - Post data into Etherpad using Curl
  - NPM: https://npmjs.org/package/ep_post_data
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* previewimages			
  - 
  - ``
  - Image previewer, paste the URL of an image or upload an image using ep_fileupload
  - NPM: https://npmjs.org/package/ep_previewimages
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* print			
  - 
  - ``
  - Support for printing, works cross browser, supports page breaks
  - NPM: https://npmjs.org/package/ep_previewimages
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* print_preview_pdf			
  - 
  - ``
  - Print Preview a PDF
  - NPM: https://npmjs.org/package/ep_print_preview_pdf
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* private_pad			
  - 
  - ``
  - Signup and login to manage private pad, share your pad with other users, add roles to users for your pads.
  - NPM: https://npmjs.org/package/ep_private_pad
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* profile_modal			
  - 
  - ``
  - profile modal for Etherpad
  - NPM: https://npmjs.org/package/ep_profile_modal
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* promclient			
  - 
  - ``
  - Prometheus client for Etherpad
  - NPM: https://npmjs.org/package/ep_promclient
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* prometheus			
  - 
  -
  - Etherpad plugin to show performance stats in /stats url
  - NPM: https://npmjs.org/package/ep_prometheus
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* prometheus_exporter			
  - 
  - ``
  - Adds a prometheus exporter on /metrics
  - NPM: https://npmjs.org/package/ep_prometheus_exporter
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* prompt_for_name			
  - 
  - ``
  - Prompt an author for their name 5 seconds after they type
  - NPM: https://npmjs.org/package/ep_prompt_for_name
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* public_view			
  - 
  - ``
  - USE THIS PLUGIN WITH CAUTION. This plugin will help make content indexable by evil search engines and the hordes of social networks waiting to suckle on the Bussum of your content. This plugin Allows search engines to get pad text contents, use with rob
  - NPM: https://npmjs.org/package/ep_public_view
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* readonly_guest			
  - 
  - ``
  - Etherpad plugin that grants read-only access to users that are not logged in.
  - NPM: https://npmjs.org/package/ep_readonly_guest
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* real_time_chat			
  - 
  - ``
  - Real time chat updates
  - NPM: https://npmjs.org/package/ep_real_time_chat
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* reference			
  - 
  - ``
  - Reference content from other Pads
  - NPM: https://npmjs.org/package/ep_reference
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* remove_savedrevision_right_side			
  - 
  - ``
  - remove savedrevision start icon from right side of toolbar
  - NPM: https://npmjs.org/package/ep_remove_savedrevision_right_side
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* resize			
  - 
  - ``
  - Receive a postMessage when Etherpad Lite pad content size changes.
  - NPM: https://npmjs.org/package/ep_resize
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* rewrite_share_paths			
  - 
  - ``
  - Rewrite share path to current URL /p/ to / for non read only and do a str.replace for read only pads -- Useful for people doing reverse proxying, team & pro pads
  - NPM: https://npmjs.org/package/ep_rewrite_share_paths
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 
 
* right_to_left			
  - 
  - ``
  - Make the text inside a Pad and Chat go from right to left
  - NPM: https://npmjs.org/package/ep_right_to_left
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* rocketchat			
  - 
  - ``
  - Integrating rocketchat with Etherpad
  - NPM: https://npmjs.org/package/ep_rocketchat
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* rss			
  - 
  - ``
  - Get an RSS feed of pad updates
  - NPM: https://npmjs.org/package/ep_rss
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* rtc			
  - 
  - ``
  - Video and audio chat without plugins powered by WebRTC -- Works in Firefox, Chrome and Chrome Frame
  - NPM: https://npmjs.org/package/ep_rtc
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* scrolltoanchor			
  - 
  - ``
  - Scroll to line containing #anchor based on a parameter of anchor in the URL, e.g. http://test.com/p/foo#anchor=Cool
  - NPM: https://npmjs.org/package/ep_scrolltoanchor
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* search			
  - 
  - ``
  - Search through all pads for a string
  - NPM: https://npmjs.org/package/ep_search
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* set_title_on_pad			
  - 
  - ``
  - Set the title on a pad in Etherpad, also includes real time updates to the UI
  - NPM: https://npmjs.org/package/ep_set_title_on_pad
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* show_whitespace			
  - 
  - ``
  - Show trailing whitespace
  - NPM: https://npmjs.org/package/ep_show_whitespace
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* signatureauth			
  - 
  - ``
  - Enable secure sign-in and signature verification from Canvas LMS with Etherpad collaborations tool.
  - NPM: https://npmjs.org/package/ep_signatureauth
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* simple_creator			
  - 
  - ``
  - Create new pads with simple ids
  - NPM: https://npmjs.org/package/ep_simple_creator
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* small_list			
  - 
  - ``
  - Adds a list of all pads on the index-page
  - NPM: https://npmjs.org/package/ep_small_list
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* social_preview			
  - 
  - ``
  - Add pad title in meta tags
  - NPM: https://npmjs.org/package/ep_social_preview
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* solar	Change Etherpad-lite 		
  - 
  - ``
  - skin variant according to sun position
  - NPM: https://npmjs.org/package/ep_solar
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* special_characters			
  - 
  - ``
  - Insert special characters into a pad
  - NPM: https://npmjs.org/package/ep_special_characters
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* spellcheck			
  - 
  - ``
  - Add support to do 'Spell checking', with a toggle on/off option in Settings
  - NPM: https://npmjs.org/package/ep_spellcheck
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* stats			
  - 
  - ``
  - See pad Stats in Etherpad
  - NPM: https://npmjs.org/package/ep_stats
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* stats_extended			
  - 
  - ``
  - Extends Etherpad stats
  - NPM: https://npmjs.org/package/ep_stats_extended
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* sticky_attributes			
  - 
  - ``
  - Add support to for attributes to stick on the caret position IE pressing bold button then typing creates bold text or hitting control b then typing creates bold text. Works for underline, italic, bold
  - NPM: https://npmjs.org/package/ep_sticky_attributes
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* subscript_and_superscript			
  - 
  - ``
  - Add support for different Fonts
  - NPM: https://npmjs.org/package/ep_subscript_and_superscript
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* table_of_contents			
  - 
  - ``
  - View a table of contents for your pad
  - NPM: https://npmjs.org/package/ep_table_of_contents
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* tables2			
  - 
  - ``
  - Adds tables to etherpad-lite
  - NPM: https://npmjs.org/package/ep_tables2
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* tables3			
  - 
  - ``
  - Adds tables to etherpad-lite
  - NPM: https://npmjs.org/package/ep_tables3
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* tables4			
  - 
  - ``
  - Insert tables into your Etherpad documents
  - NPM: https://npmjs.org/package/ep_tables4
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* template_content			
  - 
  - ``
  - Adds the ability to insert pre-defined template content into a pad.
  - NPM: https://npmjs.org/package/ep_template_content
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* termin_app_integration			
  - 
  - ``
  - Etherpad plugin for Termin App integration, has a very specific use case.
  - NPM: https://npmjs.org/package/ep_termin_app_integration
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* test_line_attrib			
  - 
  - ``
  - Etherpad plugin to allow tests for line attributes on the core code of Etherpad
  - NPM: https://npmjs.org/package/ep_test_line_attrib
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* text_statistics			
  - 
  - ``
  - Reading Ease and Grade Level of a pad
  - NPM: https://npmjs.org/package/ep_text_statistics
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* themes			
  - 
  - ``
  - Change the themes, styles & colors of different parts of Etherpad Lite
  - NPM: https://npmjs.org/package/ep_themes
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* themes_ext			
  - 
  - ``
  - An Etherpad Lite plugin that allows you to load external CSS stylesheets to change the layout.
  - NPM: https://npmjs.org/package/ep_themes_ext
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* timesliderdiff			
  - 
  - ``
  - See a diff view showing the changes between the latest pad and a revision
  - NPM: https://npmjs.org/package/ep_timesliderdiff
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* timestamp			
  - 
  - ``
  - Add a button for inserting timestamps
  - NPM: https://npmjs.org/package/ep_timestamp
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* today_pad			
  - 
  - ``
  - Etherpad lite plugin to redirect to a pad named with today's date. Call http://example.com/today to visit today's pad.
  - NPM: https://npmjs.org/package/ep_today_pad
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* translations			
  - 
  - ``
  - Plugin to override etherpad and its plugins translations
  - NPM: https://npmjs.org/package/ep_translations
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* two_editors			
  - 
  - ``
  - Two editor windows in Etherpad. Whoa.
  - NPM: https://npmjs.org/package/ep_two_editors
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* user_fontsize_version			
  - 
  - ``
  - User Pad Contents font size can be set in settings, this does not effect other peoples views
  - NPM: https://npmjs.org/package/ep_user_fontsize_version
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* user_fontsize_version_2			
  - 
  - ``
  - User Pad Contents font size can be set in settings, this does not effect other peoples views
  - NPM: https://npmjs.org/package/ep_user_fontsize_version_2
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* warn_too_much_chars			
  - 
  - ``
  - Displays a notification about the fact that the pad may be slow when you reach 150.000 chars.
  - NPM: https://npmjs.org/package/ep_warn_too_much_chars
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* webhooks			
  - 
  - ``
  - Webhooks for Etherpad Lite.
  - NPM: https://npmjs.org/package/ep_webhooks
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* webpack			
  - 
  - ``
  - ep_webpack
  - NPM: https://npmjs.org/package/ep_webpack
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* what_have_i_missed			
  - 
  - ``
  - What have I missed when I have been away from a pad? Diff view in a modal then additional functionality for reviewing changes
  - NPM: https://npmjs.org/package/ep_what_have_i_missed
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* whiteboard			
  - 
  - ``
  - Real-time drawing with the WBO Whiteboard project as an etherpad plugin (forked from ep_draw).
  - NPM: https://npmjs.org/package/ep_whiteboard
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* who_did_what			
  - 
  - ``
  - Who made what changes to a pad? A historical report available in the timeslider
  - NPM: https://npmjs.org/package/ep_who_did_what
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* workspaces			
  - 
  - ``
  - A workspace editor to edit multiple pads at once
  - NPM: https://npmjs.org/package/ep_workspaces
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* wrap			
  - 
  - ``
  - Option to disable line wrapping
  - NPM: https://npmjs.org/package/ep_wrap
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* webrtc			
  - 
  - ``
  - WebRTC based audio/video chat to Etherpad
  - NPM: https://npmjs.org/package/ep_webrtc 
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 

* wrtc_heading			
  - 
  - ``
  - Video Headings Plugin for Etherpad
  - NPM: https://npmjs.org/package/ep_wrtc_heading
  - GIT: 
  - Readme: 
  - License:  
  - Author: 
  - Try it: 
  - Alternative: 



## Important Note

This list is not a complete list and will be maintained according to our and your findings. You can submit your issues also in Thai, Burmese, Swahili, French, English, German, Chinese Trad, and Chinese Simple. And if you can speak and write another language here not listed feel free to add your comments too as we don't like to exclude qualified feedback only because it is not available in proper English!

ဤစာရင်းသည်ပြီးပြည့်စုံသောစာရင်းမဟုတ်ပါ၊ ကျွန်ုပ်တို့၏တွေ့ရှိချက်များနှင့်အညီထိန်းသိမ်းထားပါလိမ့်မည်။ မင်းရဲ့ပြသနာတွေကိုထိုင်း၊ ဗမာ၊ ဆွာဟီလီ၊ ပြင်သစ်၊ အင်္ဂလိပ်၊ ဂျာမန်၊ တရုတ်စကား၊ သင်ဤနေရာတွင်အခြားဘာသာစကား ပြော၍ ရေးသားနိုင်ပါက၎င်းသည်သင့်လျော်သောအင်္ဂလိပ်ဘာသာစကားဖြင့်မရနိုင်သောကြောင့်ကျွန်ုပ်တို့၏မှတ်ချက်များကိုလွတ်လပ်စွာထည့်နိုင်သည်။

Cette liste n'est pas une liste complète et sera maintenue selon nos et vos découvertes. Vous pouvez également soumettre vos numéros en thaï, birman, swahili, français, anglais, allemand, chinois traditionnel et chinois simple. Et si vous pouvez parler et écrire une autre langue non répertoriée ici, n'hésitez pas à ajouter vos commentaires car nous n'aimons pas exclure les commentaires qualifiés uniquement parce qu'ils ne sont pas disponibles dans un anglais correct !

Diese Liste ist keine vollständige Liste und wird nach unseren und Ihren Erkenntnissen gepflegt. Sie können Ihre Ausgaben auch in Thai, Burmesisch, Swahili, Französisch, Englisch, Deutsch, Chinesisch Trad und Chinesisch einfach einreichen. Und wenn Sie eine andere Sprache sprechen und schreiben können, die hier nicht aufgeführt ist, können Sie auch Ihre Kommentare hinzufügen, da wir qualifiziertes Feedback nicht ausschließen möchten, nur weil es nicht in richtigem Englisch verfügbar ist!

Orodha hii sio orodha kamili na itahifadhiwa kulingana na matokeo yetu na matokeo yako. Unaweza kuwasilisha maswala yako pia kwa Kithai, Kiburma, Kiswahili, Kifaransa, Kiingereza, Kijerumani, Jadi ya Wachina, na Kichina Rahisi. Na ikiwa unaweza kuzungumza na kuandika lugha nyingine hapa ambayo haijaorodheshwa jisikie huru kuongeza maoni yako pia kwani hatupendi kuwatenga maoni yaliyostahili tu kwa sababu hayapatikani kwa Kiingereza sahihi!

รายการนี้ไม่ใช่รายการที่สมบูรณ์และจะได้รับการดูแลตามผลการวิจัยของเราและผลการวิจัยของคุณ คุณสามารถส่งปัญหาของคุณเป็นภาษาไทย พม่า สวาฮิลี ฝรั่งเศส อังกฤษ เยอรมัน ตราดจีน และภาษาจีนแบบง่าย และหากคุณสามารถพูดและเขียนภาษาอื่นที่ไม่ได้อยู่ในรายการนี้ได้ อย่าลังเลที่จะเพิ่มความคิดเห็นของคุณ เนื่องจากเราไม่ต้องการยกเว้นความคิดเห็นที่ผ่านการรับรองเท่านั้น เนื่องจากไม่มีให้บริการในภาษาอังกฤษที่เหมาะสม!

