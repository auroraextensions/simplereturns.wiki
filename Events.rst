The following events are currently supported:

:Adminhtml:
    simplereturns_adminhtml_rma_create_save_before
    simplereturns_adminhtml_rma_create_save_after
    simplereturns_adminhtml_rma_edit_save_before
    simplereturns_adminhtml_rma_edit_save_after
    simplereturns_adminhtml_rma_status_edit_save_before
    simplereturns_adminhtml_rma_status_edit_save_after

:Frontend:
    simplereturns_rma_create_save_before
    simplereturns_rma_create_save_after
    simplereturns_rma_edit_save_before
    simplereturns_rma_edit_save_after

Adminhtml
"""""""""

Events dispatched in ``adminhtml`` area.

================  ===================================
Event             simplereturns_adminhtml_rma_create_save_before
Data Type         ``array``
Fields            :order_id: ``int``
                  :status: ``status``
================  ===================================

+----------------+------------+
| Key            | Value      |
+================+============+
| ``order_id``   | ``int``    |
+----------------+------------+
| ``status``     | ``string`` |
+----------------+------------+
| ``reason``     | ``string`` |
+----------------+------------+
| ``resolution`` | ``string`` |
+----------------+------------+
| ``comments``   | ``string`` |
+----------------+------------+
|  ``remote_ip`` | ``string`` |
+----------------+------------+
| ``token``      | ``string`` |
+----------------+------------+
| ``created_at`` | ``string`` |
+----------------+------------+
