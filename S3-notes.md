npm install —-save multer multer-s3 aws-sdk

react npm's 
npm install react-native-aws3 react-native-image-picker@latest --save

import ImagePicker from 'react-native-image-picker'
import { RNS3 } from 'react-native-aws3'

you need to get your keys from AWS IAM
bucket name = pix-e

example of pulling file from the bucket
'use strict'

const AWS = require('aws-sdk');
AWS.config.update({ region: 'us-west-2' });

const S3 = new AWS.S3();
const fs = require('fs');

const getFile = (file) => {
    fs.readFile(file, (err, data) => {
      if (file) {
        if (err) {
          throw err;
        }
        const params = {
          Bucket: "",
          Key: file.split('/')[2],
          ACL: "pages-read-write",
          Body: data,
        };
        S3.putObject(params, function (err, data) {
          if (err) console.log(err, err.stack);
          else console.log(data);
        })
      }
    });
};

module.exports = getFile;


example of uploading a file to s3

const AWS = require('aws-sdk');
const Busboy = require('busboy');

const BUCKET_NAME = '';
const IAM_USER_KEY = '';
const IAM_USER_SECRET = '';

function uploadToS3(file) {
  let s3bucket = new AWS.S3({
    accessKeyId: IAM_USER_KEY,
    secretAccessKey: IAM_USER_SECRET,
    Bucket: BUCKET_NAME
  });
  s3bucket.createBucket(function () {
      var params = {
        Bucket: BUCKET_NAME,
        Key: file.name,
        Body: file.data
      };
      s3bucket.upload(params, function (err, data) {
        if (err) {
          console.log('error in callback');
          console.log(err);
        }
        console.log('success');
        console.log(data);
      });
  });
}

module.exports = (app) => {
  // The following is an example of making file upload with additional body
  // parameters.
  // To make a call with PostMan
  // Don't put any headers (content-type)
  // Under body:
  // check form-data
  // Put the body with "element1": "test", "element2": image file

  app.post('/api/upload', function (req, res, next) {
    // This grabs the additional parameters so in this case passing in
    // "element1" with a value.
    const element1 = req.body.element1;

    var busboy = new Busboy({ headers: req.headers });

    // The file upload has completed
    busboy.on('finish', function() {
      console.log('Upload finished');
    
      // Grabs your file object from the request.
      const file = req.files.element2;
      console.log(file);
      
      // Begins the upload to the AWS S3
      uploadToS3(file);
    });

    req.pipe(busboy);
  });
}



