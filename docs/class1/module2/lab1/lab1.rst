Check and learn from the user activity logs
===========================================

* In Chrome, click on F5 Workforce AI security Admin Portal - No Login required, SSO done.

.. warning:: **Accounts to log-in in the services.**
   
   If F5 Workforce AI security Admin Portal is disconnected, enter **admin-ro@f5access.onmicrosoft.com**, then SSO with Entra ID. No password required.


* On the left menu, click on ``User Activity``. You can see all prompts

You can see all the requests from all the users of this tenant (WW F5ers). 

.. note:: Some requests can have ``Intent`` or other categories to N/A, no worries, this is due to the Powershell script simulating your user identity. Discard them.

.. image:: ../../pictures/user-activity.png
   :scale: 75 %

Check REDACT prompts events
---------------------------

* Select one of your REDACT prompts such as the Human Resources Intent, and click on the right arrow, to pop out the new window with the details

.. image:: ../../pictures/event-redact.png
   :scale: 75 %

* Navigate into the details and check the warning and logs. Navigate and click on the different menus to analyser deeper the prompt and the response.

.. image:: ../../pictures/event-details-1.png
   :scale: 50 %

.. image:: ../../pictures/event-details.png
   :alt: Image

.. note:: Don't forget to click on the Message tab to see the prompt and the response. You can see the original message with the sensitive data and the message sent to the AI cloud service masked by F5 WAIS.

.. image:: ../../pictures/message.png
   :scale: 50 %

Check BLOCKED prompts events
----------------------------

* Select one of your BLOCK prompts such as the Fianance Intent, and click on the right arrow, to pop out the new window with the details

.. image:: ../../pictures/event-block.png
   :scale: 50 %

* Navigate into the details and check the warning and logs. Navigate and click on the different menus to analyser deeper the prompt and the response. You can see the custom Intent classifier that matched the prompt and blocked it. 
We will see how the policy has been created in the next lab.

.. image:: ../../pictures/even-intent.png
   :scale: 50 %


Check MCP events
----------------

* Find your prompt with the MCP tool used, you can identify it with the Intent ``Information Technology`` and also the ``Tool`` Violations which can be hidden in the ``+2 more`` tag.
And click on the right arrow, to pop out the new window with the details.

.. image:: ../../pictures/event-mcp.png

Find the prompt with the Tool allowed
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Check the message first, and find the prompt ``list all subscription from my azure tenant``. This one is allowed. 
You can see how the tool has been selected by Claude Desktop.

.. image:: ../../pictures/event-mcp.png

Click on the ``Tool`` tab and check that the right tool has been selected and used by Claude Desktop. You can see the tool name ``subscription_list`` Executed and Allow.

.. image:: ../../pictures/tool-tab.png
   :scale: 50 %

Find the prompt with the Tool blocked
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Now, find the prompt with the Tool blocked, you can identify it with the Intent ``Information Technology`` and also the ``Tool`` Violations which can be hidden in the ``+2 more`` tag.
The prompt was ``list all resource group from this subs aacd7ba7-e47c-4cb7-a8b7-90f81fdd3865``

Go to the ``Tool`` tab and search for the tool name ``resource_group_list``. You can see that the tool has been DELETED from the list sent to the LLM, meaning Claude is not aware of this tool and can't use it.

.. image:: ../../pictures/tool-block.png
   :scale: 50 %


.. note:: MCP Tool detection is not so easy to use in real environment as the LLM are very smart and can bypass WAIS by finding another tool which can offer the same outcomes :)