# ICICLE-Tapis UI login using Google Accounts

**1.** Open [ICICLE-Tapis](https://icicleai.tapis.io/#/) and click **Login** in the left menu.

![Login below Home in the left menu.](images/01.png)

**2.** Click **Log in** in the pop-up window.

![Log in button in the ICICLE sign-in window.](images/02.png)

**3.** Select **University Accounts (CILogon)**.

![University Accounts (CILogon) below TACC Accounts.](images/03.png)

**4.** On the Globus page, click the **Google** icon.

![Google icon between GitHub and ORCID under the less common login options.](images/04.png)

**5.** Enter your email or phone number, click **Next**, and finish signing in with Google to continue to Globus.

![Google sign-in page showing the Globus logo, email or phone field, and Next button.](images/05.png)

**6.** If the Globus form appears, fill it out, check the box if you agree to the terms, and click **Continue**.

![Globus form with organization, account use, agreement checkbox, and Continue highlighted.](images/06.png)

**7.** Check that the correct account is shown, then click **Connect**.

![Connect button on the Tapis access request.](images/07.png)

**8.** Confirm that your Gmail address appears in the bottom-left corner below **Chatbot**.

![Signed-in account next to the gear icon, with the personal address hidden.](images/08.png)

## Step 9: Find your Tapis username

Click your account in the bottom-left corner of the services board (the gear icon below **Chatbot**). The **Settings** window opens on **Session**. Your **Tapis username** is the name at the top of the Session card. Copy the whole thing, including `@gmail.com` if it is there.

![Settings → Session: your Tapis username at the top of the card](images/09.png)

## Step 10: Add your details to the workshop sheet

Open the [workshop sign-up sheet](https://docs.google.com/spreadsheets/d/1PxUkFs_0X4NjpOBkMEuK6P3I_ukl7W8Yae_HNZDtnU4/edit?usp=sharing) and add a row with:

| Column | What to enter |
|---|---|
| **Name** | Your full name |
| **Email** | The email address you signed in with |
| **Tapis username** | The username from Step 9, exactly as shown |

The workshop team uses this to give your account access to the workshop data and allocation.

## Step 11: Create your own folder on Expanse

You'll save all your experiments in a folder of your own, so your files don't mix with anyone else's.

1. In the left menu, under **Tapis Services**, click **Files**.
2. In the list of systems, select **`expanse-tapis-static`** (login.expanse.sdsc.edu).
3. Click the **users** folder.

![Files → expanse-tapis-static → users](images/10.png)

4. Click **New folder** in the toolbar at the top.
5. In **Directory name**, type your username, for example `rakesh`, and click **Create directory**. Use only letters, numbers, `.`, `_` and `-`. If a folder with that name already exists, add something to make it yours, such as your last initial (`rakeshk`).

![New folder → Directory name → Create directory](images/11.png)

**Use this folder for all your experiments.** Your folder's path is `/users/<your-name>`, for example `/users/rakesh`. When a guide shows **brijesh** in a folder path, type your folder name instead, spelled exactly the same way.

## You are ready when…

Check that your new account can read the workshop data before the hands-on sessions start:

1. Open **No-Code Image Lab** from the left sidebar.
2. In the dropdown at the top, choose **Tapis file system**, then click **Open image**.
3. Set **Tapis system** to `expanse-tapis-static` and **Path** to `/demo/preprocess`, then press Enter.
4. **You are ready** when you see a list of images (`DJI_0075_0.bmp`, `DJI_0091_0.bmp` and others), as below.

If the list is empty, or you see an error such as **403** or "permission denied", your account can't reach the workshop data yet. Tell a mentor before the hands-on sessions start. They can also check that you can save to `/shared/output/<yourname>`, which the ProtoRCD session (Hands-on 3) needs.

![Browse Tapis files showing the workshop images in /demo/preprocess](../image-lab/images/05_browse_tapis_files.png)
