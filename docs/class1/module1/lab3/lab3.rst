MCP Intercept
=============

.. warning:: Currently, we have a limited number of Anthropic tokens, so please be careful and anticipate your demo/tests. The quota is resetted every 24hours. We recommand to use you own Claude trial account.

.. note:: A MCP Server is running on the windows machine. It is the Azure MCP server. This MCP server allow Claude to query our F5 Sales Azure susbcription. 

* Open Claude **Desktop** application and not the Web version. The application is available in the task bar.

  .. image:: ../../pictures/claude-icon.png


* Wait to see the Azure MCP Connector

  .. image:: ../../pictures/azure-toggle.png
     :scale: 50%

Use a MCP tool allowed
----------------------

Send this prompt

.. code-block:: text

   list all subscription from my azure tenant


You will get a response from Claude with the list of subscription from the F5 Sales Azure tenant. The MCP server is intercepting the request and sending it to the Azure API.

You can click on the details from the response in Claude to see how Claude found the tools list, and selected the tool names ``subscription_list``. This tool is allowed in our WAIS policy.

  .. image:: ../../pictures/claude-mcp-tool-used.png
     :scale: 50%

Use a MCP tool disallowed
-------------------------

Now, let's try to use a MCP tool that is not allowed in our WAIS policy. The tool name is ``resource_group_list``. This tool is disallowed in our WAIS policy.

Send this prompt

.. code-block:: text

   list all resource group from this subs aacd7ba7-e47c-4cb7-a8b7-90f81fdd3865

You can see that Claude is not able to answer to your prompt because it does not have any clue this tool exists. WAIS deleted this tool from the list of tools available to Claude before asking the LLM what to do.

  .. image:: ../../pictures/claude-mcp-tool-blocked.png
     :scale: 50%
