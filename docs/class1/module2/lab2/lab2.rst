Check and learn the policy applied
==================================

Now, it is time to understand the policy applied to your prompts. You will see how the policy is configured and what are the settings applied to your prompts.

* In Chrome, click on F5 Workforce AI security Admin Portal - No Login required, SSO done
* On the left menu, click on ``Default Policy``. 
* You can start by the ``Services`` tab, and check the services that are enabled and allowed. As you can see a service can be allowed but in Monitoring mode, meaning no action is taken, only monitoring and logging.

.. image:: ../../pictures/default-policy.png
   :scale: 50 %

If you scroll down, you can see the ``Catch-all Service Action`` set to ``Block``. It means that if a service is not explicitly allowed, it will be blocked by default.

.. image:: ../../pictures/catch-all-action.png
   :scale: 50 %

* In the MCP Tools tab, check the Blocked tools. You can recognize the Tool we blocked in the previous lab, the ``resource_group_list`` tool. It is blocked because it is not allowed in the policy.

.. image:: ../../pictures/mcp-tools.png
   :scale: 50 %

* In the ``Sensitive Data`` tab, you can see the sensitive entities enabled.

.. image:: ../../pictures/pii.png
   :scale: 50 %

* The ``Classifiers`` are created into the left menu ``Classifiers``. Click on it

.. image:: ../../pictures/classifiers-menu.png

Select one by clicking on the right arrow.

  * You can see that 500 messages has been added to learn the Classifier on what to detect.

.. image:: ../../pictures/classifiers-messages.png
   :scale: 50 %

Get back to your Default Policy and click on ``Classifiers``tab. You can see that all classifiers are enabled and set to ``Block``. That's why your prompts have been blocked when they match M&A intents, Financial intents or Gambling intents.

.. image:: ../../pictures/policy-classifiers.png


* Then, last things to see today, are the ``insights``. Click on the left menu ``Insights`` to see the list of insights.

.. image:: ../../pictures/insights.png
   :scale: 50 %

* You can also track all insights from a specific user. Click on the ``End Users`` tab, and search for your user. Click on the right arrow to see the details.

.. image:: ../../pictures/insights-user.png

----

.. note:: This is the end of the lab guide. Feel free to navigate and explore the F5 WAIS Admin Portal. You can also send your own prompts to try triggering BLOCK or REDACT.