# GitHub Repo & Slack for Code Sprint
* [Link to the MathDetective backend parent GitHub Repo](https://github.com/benetech/MathDetective) 
* [Link to the (currently empty) frontend GitHub Repo](https://github.com/diagram-codesprint/2018-math-detective-frontend) 
* [Link to the (currently empty) ML/AI OCR evaluator GitHub Repo](https://github.com/diagram-codesprint/2018-math-detective-ocr-evaluator)
* [Link to Slack Channel](https://join.slack.com/t/diagram2018codesprint/shared_invite/enQtMzc1NDkyNzcxNDczLThkZjIyZWMyMWRlYjI5MTlkNTc5MDllYjMwYTFiYzBhMjQ5NjRhY2MyYjdkZWI2NjRiZmY2NTM2ZTgyOWNlYzU)

# Background Information
Build a transcription workflow that leverages machine learning and OCR to automatically identify math equations, transcribe them, and replace images in textbooks with semantic math. This project is being explored as a pilot using 5 textbooks from the Bookshare collection. This project has been in development for a few months, so the primary goals at the Code Sprint will be to: 

1. Create a front-end web-based tool that allows users to identify and fix any errors produced in the labeling and OCR transcription process. Technologies we're considering for this are ReactJS and the Material UI React component library but we're open to suggestions.
2. Explore ways to compare the outputted OCR (INFTY and MathPix) against the original image to increase the selection criteria and accuracy of the transcribed math. One idea we had is to use image similarity to attempt to determine which OCR output, when rendered by Firefox, looks visually the most similar to the source image. That being said we're very open to other ways to determine which OCR process is the most accurate for a given image.

# Project: Math Detective
* Ron Ellis (Lead)
* Miguel Juarez
* Sujeeth Thirumalai
* Shane Lian
* Kartik Sawhney

# Frontend Mockups
![](https://dl.boxcloud.com/api/2.0/internal_files/296911095143/versions/312576050183/representations/png_paged_2048x2048/content/1.png?access_token=1!O8hX2kSdPdD4qatRJwKJN3sPJXfCBV8w_ytuJDqHarpWXwd8UZhJkNNKTal1du66OmVOjjkghy4FmqzmuLEweMQE_Vz2ms_-rrX2toqH45yg78u_ZrVDpD4wQOW2iIb1tG1AHNM8Rv2fdoaX4uy2Md4trd_g4z_37VbZHadD2MKb9j3Gvfp0-79g-M05mdpF_5tq_VeowyDlgwp56S3PtdsgpVfdJ0UJqpK6v-gjO05jqyQwHjENTBumguSI_WK9zcUUjmMNA-R-lUNcg0o-9GGz63WZYTVLPGeZ-KDVQ2vSa03_D_QtJ3XGUeNqdjcPrTD9Zsa5xanz3VOazoriLihK5Ig7wBT_uS7fg1IG9xQc2HwP1oyGhCwJgMcplkh8jlJVrWkaSUtGWqoF8A..&box_client_name=box-content-preview&box_client_version=1.44.0)

![](https://dl.boxcloud.com/api/2.0/internal_files/296891346243/versions/312556287891/representations/png_paged_2048x2048/content/1.png?access_token=1!JBPt4HZ-Mz2WVTpQ3xHdy4JJ_oGDTZ09HGdf9TmA9eyvB9_i8s0gOWUDuRd6rU9_6gL7EN1onqyJ__AI5HJUMLk9NmHOoJeD4gIBteynqkPiJ8wkpyIUgsMhgNoT22ZGbQ2uTxI3xiUU0vu9ypgq7Oz_GFf5NOeU0JGMH-3gVL7mN4GUoQQU7x3KN7q_gxGwBJuQFL2-WPCS2cVQmWV9uAiY2upgnpFNDDAwHqVwqrgyzgXf-Huy4rykVeCwaQm4FRPP2MKgXB9lUivVP3nGpcQiQZ0IDmkTKMoSXZGjtlWQkQ2_wBtV5gQUkaCrFGjF1kNL3e0MHcdOimqj84XX_7_RfCv7UlE82jvmKeC8hAqVf-7sUsg3YH_UDwBdEZ4_cMUgz1sXsmQSEkHNAg..&box_client_name=box-content-preview&box_client_version=1.44.0)

![](https://dl.boxcloud.com/api/2.0/internal_files/296903594192/versions/312577785298/representations/png_paged_2048x2048/content/1.png?access_token=1!C5m-NKFsGLC_kLO89reZa4MAkn_mch-EcQCE_objQnQLE31_T4aiZ9Pc1dDCZ6LZzD1H15u80QR2o-_jPsOufNGSL9vU1_uWP-ddM0UYlVIi_wU5TGA28znRVV_B-mPyYzWmM0wAGY4qEQCdU3d7uvBCFyJ3nvuNVIcFq4hjMaP6SyTUQx_pWXpiGRb1MGhqrxHw71y10n4iLqdayLT5TDxcJ36oKSmeUMugzY8pkNQrNXekCJ_A_G2GyY3NZBnrTPOOY61Za78mEccgXKE9RZy7R_8wG7cMTyPDDuVu_dflcJDoHEo97RiP9XFP5HYcnnOa6EZl0UNd3o2TkWvWW5abRj89eq9l1bYaffjWy-hPLL163flKKEgk3Po1RTqSQeDwB6OxNMw4u-hbGw..&box_client_name=box-content-preview&box_client_version=1.44.0)