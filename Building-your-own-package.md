Actually, the latest OpenWrt release and snapshot are built automatically every week.

If you want to build the latest usteer-ng release for the OpenWrt version you are currently using, you can simply fork this repository and run the Publish GitHub Action with an OpenWrt version override (for example: 24.10-SNAPSHOT) to create an IPK instead of the default APK.

Step-by-step: Running the “Publish” GitHub Action
Fork the repository

1. Go to the NilsRo/usteer-ng repository on GitHub.
  1. Click Fork in the top-right corner to create your own copy.

Open the Actions tab

In your fork, click on the Actions tab.

If Actions are not yet enabled, confirm the prompt to enable GitHub Actions for your fork.

Select the “Publish” workflow

In the list of workflows on the left, click on Publish.

You will see the workflow description and past runs (if any).

Trigger a new workflow run

Click the Run workflow button.

A small dialog will open with input fields.

Set the OpenWrt version override

In the OpenWrt version override field, enter the version you want to build for, e.g.:

24.10-SNAPSHOT

Leave other inputs at their defaults unless you know you need to change them.

Start the workflow

Click Run workflow to start the Publish job.

GitHub will queue and then execute the workflow.

Monitor the build

After a few seconds, a new run appears in the list.

Click on the run to see detailed logs and job status.

Wait until the run finishes with a green Success badge.

Download the generated IPK

On the successful run page, scroll down to the Artifacts section.

Download the artifact containing the built IPK package for your specified OpenWrt version.

Install the IPK on your OpenWrt device

Copy the IPK to your router (e.g. via scp).

Install it using opkg install /path/to/usteer-ng.ipk.

You now have a custom-built usteer-ng package tailored to your OpenWrt version.