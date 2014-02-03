### Project settings

    {
        <connection_name>: {
            host: {string},

            username: {null|string=null}, // null means anonymous manipulation
            password: {null|string=""},

            path: {string="/"}, // your project's root path on the _server_

            upload_on_save: {bool=true}, // whether upload on save or manually
            download_on_open: {bool=false}, // checks whether there's a newer remote file on opening a file
            overwrite_newer_prevention: {bool=true}, // overwrite protection when remote file is newer
            upload_delay: {int=0}, // delays [seconds] upload triggered by upload_on_save
            use_tempfile: {bool=true}, // when downloading first download to temporary file and then replace it

            encoding: {string=auto}, // encoding for filenames on FTP server;auto = UTF8 if extension enabled, else nothing
            port: {int=21}, // remote port, pretty much always 21, unless SFTP
            tls: {bool=false}, // set true to use secured transfer, recommended! (server needs to support)
            passive: {bool=true}, // whether to use passive or active connection
            timeout: {int=30}, // [seconds] to invalidate the cached connection
            ignore: {null|string}, // regular expression, matched against file path - not applied for downloading
            time_offset: {int=0}, // [seconds] to adjust for a different timezone of server
            set_remote_lastmodified: {bool=true}, // if MFMT extension is availible, will set true lastModified based on local file

            default_folder_permissions: {string=755}, // default permissions for newly created folders
            default_local_permissions: {null|string="auto"}, // permissions for downloaded files, "auto" = same as on server
            always_sync_local_permissions: {bool=true}, // set permissions for downloaded file even if it already exists

            after_save_watch: {null|list<list<subfolder, filepatter>>=null} // after save watch
            // example: [ [ "code/assets/css", "*.css" ], [ "code/assets/", "*.jpg, *.png, *.gif" ] ]
            // more in Wiki

        } //,
        // <connection2_name>: { ... }
    }