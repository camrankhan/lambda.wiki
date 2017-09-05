`'use strict';`

`var AWS = require('aws-sdk');`
`var kms = new AWS.KMS();`

`exports.handler = (event, context, callback) => {`
    `const request = event.Records[0].cf.request;`
    `const uri_orig = request.uri;`

    `if( request.uri.match('/documents_property/') ){`
        `decryptValue( request, uri_orig.replace('/documents_property/', '') , 'UpLoaDs/documents/property/', callback );`
        `return;`
    `}`

    `if( request.uri.match('/inspection_report/') ){`
        `request.uri = uri_orig.replace('/inspection_report/', 'UpLoaDs/files/inspection/');`
    `}`

    `callback(null, request);`
`};`

`function decryptValue( request, encrypted, destination_path, callback ){`
    `encrypted = unescape(encrypted);`

    `kms.decrypt({CiphertextBlob: new Buffer(encrypted, 'base64')}, (err, data) => {`
        `if( err ){`
            `console.log('Decrypt error:', err);`
            `return callback(err);`
        `}`

        `var decrypted = data.Plaintext.toString('ascii');`
        `request.uri = destination_path + decrypted;`
        `callback(null, request);`
    `});`
`}`