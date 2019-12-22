The following events are currently supported:

Adminhtml
---------

|  [#one]_ simplereturns_adminhtml_rma_create_save_before
|  [#two]_ simplereturns_adminhtml_rma_create_save_after
|  [#three]_ simplereturns_adminhtml_rma_edit_save_before
|  [#four]_ simplereturns_adminhtml_rma_edit_save_after
|  [#five]_ simplereturns_adminhtml_rma_status_edit_save_before
|  [#six]_ simplereturns_adminhtml_rma_status_edit_save_after

Frontend
--------

|  [#seven]_ simplereturns_rma_create_save_before
|  [#eight]_ simplereturns_rma_create_save_after
|  [#nine]_ simplereturns_rma_edit_save_before
|  [#ten]_ simplereturns_rma_edit_save_after

Events
------

.. [#one] **simplereturns_adminhtml_rma_create_save_before**

================  ===================================
Event             [#one] **simplereturns_adminhtml_rma_create_save_before**
Area              ``adminhtml``
Class             |AdminhtmlRmaCreateSaveBeforeClass|_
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

.. |AdminhtmlRmaCreateSaveBeforeClass| replace:: ``AuroraExtensions\SimpleReturns\Controller\Adminhtml\Rma\CreatePost``
.. _AdminhtmlRmaCreateSaveBeforeClass: https://github.com/auroraextensions/simplereturns/blob/master/Controller/Adminhtml/Rma/CreatePost.php

.. [#two] **simplereturns_adminhtml_rma_create_save_after**

================  ===================================
Area              ``adminhtml``
Class             |AdminhtmlRmaCreateSaveAfterClass|_
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
================  ===================================

.. |AdminhtmlRmaCreateSaveAfterClass| replace:: ``AuroraExtensions\SimpleReturns\Controller\Adminhtml\Rma\CreatePost``
.. _AdminhtmlRmaCreateSaveAfterClass: https://github.com/auroraextensions/simplereturns/blob/master/Controller/Adminhtml/Rma/CreatePost.php

.. [#three] **simplereturns_adminhtml_rma_edit_save_before**

================  ===================================
Area              ``adminhtml``
Class             |AdminhtmlRmaEditSaveBeforeClass|_
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
                  :status: ``string``
                  :reason: ``string``
                  :resolution: ``string``
                  :comments: ``string``
================  ===================================

.. |AdminhtmlRmaEditSaveBeforeClass| replace:: ``AuroraExtensions\SimpleReturns\Controller\Adminhtml\Rma\EditPost``
.. _AdminhtmlRmaEditSaveBeforeClass: https://github.com/auroraextensions/simplereturns/blob/master/Controller/Adminhtml/Rma/EditPost.php

.. [#four] **simplereturns_adminhtml_rma_edit_save_after**

================  ===================================
Area              ``adminhtml``
Class             |AdminhtmlRmaEditSaveAfterClass|_
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
================  ===================================

.. |AdminhtmlRmaEditSaveAfterClass| replace:: ``AuroraExtensions\SimpleReturns\Controller\Adminhtml\Rma\EditPost``
.. _AdminhtmlRmaEditSaveAfterClass: https://github.com/auroraextensions/simplereturns/blob/master/Controller/Adminhtml/Rma/EditPost.php

.. [#five] **simplereturns_adminhtml_rma_status_edit_save_before**

================  ===================================
Area              ``adminhtml``
Class             |AdminhtmlRmaStatusEditSaveBeforeClass|_
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
                  :status: ``string``
================  ===================================

.. |AdminhtmlRmaStatusEditSaveBeforeClass| replace:: ``AuroraExtensions\SimpleReturns\Controller\Adminhtml\Rma\Status\EditPost``
.. _AdminhtmlRmaStatusEditSaveBeforeClass: https://github.com/auroraextensions/simplereturns/blob/master/Controller/Adminhtml/Rma/Status/EditPost.php

.. [#six] **simplereturns_adminhtml_rma_status_edit_save_after**

================  ===================================
Area              ``adminhtml``
Class             |AdminhtmlRmaStatusEditSaveAfterClass|_
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
================  ===================================

.. |AdminhtmlRmaStatusEditSaveAfterClass| replace:: ``AuroraExtensions\SimpleReturns\Controller\Adminhtml\Rma\Status\EditPost``
.. _AdminhtmlRmaStatusEditSaveAfterClass: https://github.com/auroraextensions/simplereturns/blob/master/Controller/Adminhtml/Rma/Status/EditPost.php

.. [#seven] **simplereturns_rma_create_save_before**

================  ===================================
Area              ``frontend``
Class             |FrontendRmaCreateSaveBeforeClass|_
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

.. |FrontendRmaCreateSaveBeforeClass| replace:: ``AuroraExtensions\SimpleReturns\Controller\Rma\CreatePost``
.. _FrontendRmaCreateSaveBeforeClass: https://github.com/auroraextensions/simplereturns/blob/master/Controller/Rma/CreatePost.php

.. [#eight] **simplereturns_rma_create_save_after**

================  ===================================
Area              ``frontend``
Class             |FrontendRmaCreateSaveAfterClass|_
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
================  ===================================

.. |FrontendRmaCreateSaveAfterClass| replace:: ``AuroraExtensions\SimpleReturns\Controller\Rma\CreatePost``
.. _FrontendRmaCreateSaveAfterClass: https://github.com/auroraextensions/simplereturns/blob/master/Controller/Rma/CreatePost.php

.. [#nine] **simplereturns_rma_edit_save_before**

================  ===================================
Area              ``frontend``
Class             |FrontendRmaEditSaveBeforeClass|_
Type              ``array``
Fields            :rma_id: ``int``
                  :status: ``string``
                  :reason: ``string``
                  :resolution: ``string``
                  :comments: ``string``
                  :remote_ip: ``string``
                  :token: ``string``
================  ===================================

.. |FrontendRmaEditSaveBeforeClass| replace:: ``AuroraExtensions\SimpleReturns\Controller\Rma\EditPost``
.. _FrontendRmaEditSaveBeforeClass: https://github.com/auroraextensions/simplereturns/blob/master/Controller/Rma/EditPost.php

.. [#ten] **simplereturns_rma_edit_save_after**

================  ===================================
Area              ``frontend``
Class             |FrontendRmaEditSaveAfterClass|_
Type              ``array``
Fields            :rma: ``SimpleReturnInterface``
================  ===================================

.. |FrontendRmaEditSaveAfterClass| replace:: ``AuroraExtensions\SimpleReturns\Controller\Rma\EditPost``
.. _FrontendRmaEditSaveAfterClass: https://github.com/auroraextensions/simplereturns/blob/master/Controller/Rma/EditPost.php
