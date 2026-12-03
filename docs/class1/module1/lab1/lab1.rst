Connect to the Client and discover the AI services
==================================================

The Windows 11 machine has several tools already installed and configured

* Google Chrome
* Claude Desktop
* A MCP Server


.. note:: SSO is enabled for the F5 WAIS Console access - It is an EntraID SSO **admin-ro@f5access.onmicrosoft.com**. No need to enter a password. You will be automatically logged in with the account already saved in Chrome.

.. warning:: **Accounts to log-in in the services (ChatGPT, Claude ...).**
   
   Please use your own and personal accounts to log-in in the services (ChatGPT, Claude ...). The account set into the lab has a very limited number of tokens.
   If you don't want to use you own trial accounts, select Google Auth and choose the account already saved in Chrome (fdemo2026@gmail.com). The password is into the UDF Description section.

Login to win 11 RDP
-------------------

* login : ``user``
* password : ``user``

.. note:: A powershell script automatically runs on the first login to install and configure the Proxy settigns (PAC file, user authentication ...). 
   
   You can notice a custom email address set just for your session.

   .. image:: ../../pictures/powershell.png


Open Chrome
-----------

You can find several bookmarks

* F5 Workforce AI security READY - check demo status
* F5 Workforce AI security Admin Portal - READ ONLY access to the F5 Workforce AI security Portal
* ChatGPT, Claude and GMAIL

.. image:: ../../pictures/bookmarks.png
