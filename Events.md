## Table of Contents

+ [Overview](#overview)
+ [Adminhtml](#adminhtml)
+ [Frontend](#frontend)

## Overview

The following events are currently supported:

+ [Adminhtml](#adminhtml)
  - `simplereturns_adminhtml_rma_create_save_before`
  - `simplereturns_adminhtml_rma_create_save_after`
  - `simplereturns_adminhtml_rma_edit_save_before`
  - `simplereturns_adminhtml_rma_edit_save_after`
  - `simplereturns_adminhtml_rma_status_edit_save_before`
  - `simplereturns_adminhtml_rma_status_edit_save_after`
+ [Frontend](#frontend)
  - `simplereturns_rma_create_save_before`
  - `simplereturns_rma_create_save_after`
  - `simplereturns_rma_edit_save_before`
  - `simplereturns_rma_edit_save_after`

## Adminhtml

Events dispatched in `adminhtml` area.

+ Name: `simplereturns_adminhtml_rma_create_save_before`
+ Data: `array`
  - `order_id` => `int`
  - `status` => `string`
  - `reason` => `string`
  - `resolution` => `string`
  - `comments` => `string`
  - `remote_ip` => `string`
  - `token` => `string`
  - `created_at` => `string`

---

+ Name: `simplereturns_adminhtml_rma_create_save_after`
+ Data: `array`
  - `rma` => `SimpleReturnInterface`

---

+ Name: `simplereturns_adminhtml_rma_edit_save_before`
+ Data: `array`
  - `rma` => `SimpleReturnInterface`
  - `status` => `string` ~ The new status
  - `reason` => `string` ~ The new reason
  - `resolution` => `string` ~ The new resolution
  - `comments` => `string` ~ The new comments

---

+ Name: `simplereturns_adminhtml_rma_edit_save_after`
+ Data: `array`
  - `rma` => `SimpleReturnInterface`

## Frontend

Events dispatched in `frontend` area.

+ Name: `simplereturns_rma_create_save_before`
+ Data: `array`
  - `order_id` => `int`
  - `status` => `string` ~ Default RMA status
  - `reason` => `string`
  - `resolution` => `string`
  - `comments` => `string`
  - `remote_ip` => `string`
  - `token` => `string`
  - `created_at` => `string`

---

+ Name: `simplereturns_rma_create_save_after`
+ Data: `array`
  - `rma` => `SimpleReturnInterface`

---

+ Name: `simplereturns_rma_edit_save_before`
+ Data: `array`
  - `rma_id` => `int`
  - `status` => `string`
  - `reason` => `string`
  - `resolution` => `string`
  - `comments` => `string`
  - `remote_ip` => `string`
  - `token` => `string`

---

+ Name: `simplereturns_rma_edit_save_after`
+ Data: `array`
  - `rma` => `SimpleReturnInterface`
