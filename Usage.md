This application operates by taking in the EULA document in two possible formats: (1) text that is copied and pasted into the app and (2) a PDF document that is uploaded to the app. Here, we walk through these two user flows with example documents provided in the repository.

# Input Flow 1: Text Input
## Step 1
Upon starting the application, this default screen should be seen, with the `Text Input` tab selected on the left-hand-side Input box.
![](https://user-images.githubusercontent.com/40625355/110261269-5ede0d80-7f64-11eb-9f3c-1e0faf42a6ce.png)

## Step 2
Copy and paste the text provided in [frontend/test/sample_eula.txt](https://github.com/cs130-w21/22/blob/master/frontend/test/sample_eula.txt) paste into input box titled `Paste your agreement`.
![](https://user-images.githubusercontent.com/40625355/110261568-926d6780-7f65-11eb-8a2c-fa0c5d1c4075.png)

## Step 3
Click 'Calculate'. The backend should take from 10 seconds to a minute to make a prediction. In the meantime, you should see a screen on the right-hand-side box showing that the calculation is in progress.
![](https://user-images.githubusercontent.com/40625355/110261697-0f98dc80-7f66-11eb-8c59-f99cf35bf2de.png)

## Step 4
When the results are returned, check that the screen looks as shown below. This EULA example should be classified as ethical as shown in the green box with a brief summary.
![](https://user-images.githubusercontent.com/40625355/110261741-39520380-7f66-11eb-9435-9bc6647a9286.png)

# Input Flow 2: Upload PDF
## Step 1
Now when the application is started click on the `Upload PDF`tab of the left-hand-side Input box.
![](https://user-images.githubusercontent.com/40625355/110261856-a6fe2f80-7f66-11eb-9249-52883be3491d.png)

## Step 2
Download the sample EULA PDF provided in [frontend/test/sample_eula.pdf](https://github.com/cs130-w21/22/blob/master/frontend/test/sample_eula.pdf) and click on the blue area in the Input box. Select this file from your local machine.
![](https://user-images.githubusercontent.com/40625355/110262189-ba5dca80-7f67-11eb-8d15-66c2310cc5a7.png)

You may alternatively drag and drop this file into the blue box. Once the file is selected, the below screen should be seen, indicating that the calculation is ready to be made.
![](https://user-images.githubusercontent.com/40625355/110262309-26403300-7f68-11eb-9763-36648603f548.png)

## Step 3
Click 'Calculate'. The backend should take from 10 seconds to a minute to make a prediction. In the meantime, you should see a screen on the right-hand-side box showing that the calculation is in progress.
![](https://user-images.githubusercontent.com/40625355/110262365-512a8700-7f68-11eb-9358-60cabb152da8.png)

## Step 4
When the results are returned, check that the screen looks as shown below. This EULA example should be classified as unethical as shown in the red box.
![](https://user-images.githubusercontent.com/40625355/110262440-8931ca00-7f68-11eb-9550-b909a07aa8fb.png)

# Error from Backend
If the backend server returns an error, the right-hand-side Output box should display the following error screen with a clear error message.
![](https://github.com/cs130-w21/22/blob/master/frontend/public/error_screen.png)