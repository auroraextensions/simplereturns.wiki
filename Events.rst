The following events are currently supported:

**Adminhtml:**

| [#]_ simplereturns_adminhtml_rma_create_save_before
| [#]_ simplereturns_adminhtml_rma_create_save_after
| [#]_ simplereturns_adminhtml_rma_edit_save_before
| [#]_ simplereturns_adminhtml_rma_edit_save_after
| [#]_ simplereturns_adminhtml_rma_status_edit_save_before
| [#]_ simplereturns_adminhtml_rma_status_edit_save_after

..

**Frontend:**

| [#]_ simplereturns_rma_create_save_before
| [#]_ simplereturns_rma_create_save_after
| [#]_ simplereturns_rma_edit_save_before
| [#]_ simplereturns_rma_edit_save_after

Adminhtml
"""""""""

Events dispatched in ``adminhtml`` area.

.. [#] **simplereturns_adminhtml_rma_create_save_before**

================  ===================================
Type              ``array``
Fields            :order_id: ``int``
                  :status: ``string``
                  :reason: ``string``
                  :resolution: ``string``
                  :comments: ``string``
                  :remote_ip: ``string``
                  :token: ``string``
                  :created_at: ``string``
================  ===================================

.. [#] **simplereturns_adminhtml_rma_create_save_after**

================  ===================================
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
================  ===================================

.. [#] **simplereturns_adminhtml_rma_edit_save_before**

================  ===================================
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
                  :status: ``string``
                  :reason: ``string``
                  :resolution: ``string``
                  :comments: ``string``
================  ===================================

.. [#] **simplereturns_adminhtml_rma_edit_save_after**

================  ===================================
Class             |AuroraExtensions\SimpleReturns\Controller\Adminhtml\Rma\EditPost|_
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
================  ===================================

.. |AuroraExtensions\SimpleReturns\Controller\Adminhtml\Rma\EditPost| replace:: ``AuroraExtensions\SimpleReturns\Controller\Adminhtml\Rma\EditPost``
.. _AuroraExtensions\SimpleReturns\Controller\Adminhtml\Rma\EditPost: https://github.com/auroraextensions/simplereturns/blob/master/Controller/Adminhtml/Rma/EditPost.php

.. [#] **simplereturns_adminhtml_rma_status_edit_save_before**

================  ===================================
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
                  :status: ``string``
================  ===================================

.. [#] **simplereturns_adminhtml_rma_status_edit_save_after**

================  ===================================
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
================  ===================================

Frontend
""""""""

.. [#] **simplereturns_rma_create_save_before**

================  ===================================
Type              ``array``
Fields            :order_id: ``int``
                  :status: ``string``
                  :reason: ``string``
                  :resolution: ``string``
                  :comments: ``string``
                  :remote_ip: ``string``
                  :token: ``string``
                  :created_at: ``string``
================  ===================================

.. [#] **simplereturns_rma_create_save_after**

================  ===================================
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
================  ===================================

.. [#] **simplereturns_rma_edit_save_before**

================  ===================================
Type              ``array``
Fields            :rma_id: ``int``
                  :status: ``string``
                  :reason: ``string``
                  :resolution: ``string``
                  :comments: ``string``
                  :remote_ip: ``string``
                  :token: ``string``
================  ===================================

.. [#] **simplereturns_rma_edit_save_after**

================  ===================================
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
================  ===================================
