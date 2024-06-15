# Device Management API for Scrutiny

This API provides endpoints for managing devices and configurations.

## Base URL

`/basePath/api`

## Endpoints

### Health Check

#### GET `/health`

Check the health of the system.

- **Responses:**
  - `200`: Health check successful
  - `500`: Health check failed

### Send Test Notification

#### POST `/health/notify`

Send a test notification to check if notifications are configured correctly.

- **Responses:**
  - `200`: Notification sent successfully
  - `500`: Notification sending failed

### Register Devices

#### POST `/devices/register`

Register new devices detected by collectors.

- **Request Body:**
  - `DeviceWrapper` (JSON)

- **Responses:**
  - `200`: Devices registered successfully
  - `500`: Device registration failed

### Get Devices Summary

#### GET `/summary`

Get a summary of all devices.

- **Responses:**
  - `200`: Devices summary retrieved successfully
    - `Data`: `DeviceSummary` (JSON)
  - `500`: Failed to retrieve devices summary

### Get Devices Temperature History

#### GET `/summary/temp`

Get the temperature history of devices.

- **Query Parameters:**
  - `duration_key` (optional): Duration key for temperature history, default is `week`.

- **Responses:**
  - `200`: Temperature history retrieved successfully
    - `Data`: `SmartTemperature` (JSON)
  - `500`: Failed to retrieve temperature history

### Upload Device Metrics

#### POST `/device/{wwn}/smart`

Upload device metrics.

- **Path Parameters:**
  - `wwn`: The World Wide Name of the device

- **Request Body:**
  - `SmartInfo` (JSON)

- **Responses:**
  - `200`: Device metrics uploaded successfully
  - `400`: Bad request
  - `500`: Failed to upload device metrics

### Upload Device Self-Tests

#### POST `/device/{wwn}/selftest`

Upload device self-tests.

- **Path Parameters:**
  - `wwn`: The World Wide Name of the device

- **Responses:**
  - `200`: Device self-tests uploaded successfully
  - `400`: Bad request
  - `500`: Failed to upload device self-tests

### Get Device Details

#### GET `/device/{wwn}/details`

Get details of a specific device.

- **Path Parameters:**
  - `wwn`: The World Wide Name of the device

- **Query Parameters:**
  - `duration_key` (optional): Duration key for smart results, default is `forever`.

- **Responses:**
  - `200`: Device details retrieved successfully
    - `Data`: TODO:
  - `500`: Failed to retrieve device details

### Delete Device

#### DELETE `/device/{wwn}`

Delete a specific device.

- **Path Parameters:**
  - `wwn`: The World Wide Name of the device

- **Responses:**
  - `200`: Device deleted successfully
  - `500`: Failed to delete device

### Get Settings

#### GET `/settings`

Get application settings.

- **Responses:**
  - `200`: Settings retrieved successfully
  - `500`: Failed to retrieve settings

### Save Settings

#### POST `/settings`

Save application settings.

- **Request Body:**
  - `Settings` (JSON)

- **Responses:**
  - `200`: Settings saved successfully
  - `500`: Failed to save settings

## Components

### Schemas

#### DeviceWrapper

```json
{
  "success": "boolean",
  "errors": ["string"],
  "data": [
    {
      "CreatedAt": "string",
      "UpdatedAt": "string",
      "DeletedAt": "string",
      "WWN": "string",
      "device_name": "string",
      "device_uuid": "string",
      "device_serial_id": "string",
      "device_label": "string",
      "manufacturer": "string",
      "model_name": "string",
      "interface_type": "string",
      "interface_speed": "string",
      "serial_number": "string",
      "firmware": "string",
      "rotational_speed": "integer",
      "capacity": "integer",
      "form_factor": "string",
      "smart_support": "boolean",
      "device_protocol": "string",
      "device_type": "string",
      "label": "string",
      "host_id": "string",
      "device_status": "string"
    }
  ]
}
```

#### Device

```json
{
  "device": {
    "CreatedAt": "string",
    "UpdatedAt": "string",
    "DeletedAt": "string",
    "WWN": "string",
    "device_name": "string",
    "device_uuid": "string",
    "device_serial_id": "string",
    "device_label": "string",
    "manufacturer": "string",
    "model_name": "string",
    "interface_type": "string",
    "interface_speed": "string",
    "serial_number": "string",
    "firmware": "string",
    "rotational_speed": "integer",
    "capacity": "integer",
    "form_factor": "string",
    "smart_support": "boolean",
    "device_protocol": "string",
    "device_type": "string",
    "label": "string",
    "host_id": "string",
    "device_status": "string"
  },
  "smart": {
    "collector_date": "string",
    "temp": "integer",
    "power_on_hours": "integer"
  },
  "temp_history": [
    {
      "date": "string",
      "temp": "integer"
    }
  ]
}
```

#### SmartTemperature

```json
{
  "date": "string",
  "temp": "integer"
}
```

#### SmartInfo

```json
{
  "json_format_version": ["integer"],
  "smartctl": {
    "version": ["integer"],
    "svn_revision": "string",
    "platform_info": "string",
    "build_info": "string",
    "argv": ["string"],
    "exit_status": "integer",
    "messages": [
      {
        "string": "string",
        "severity": "string"
      }
    ]
  },
  "device": {
    "name": "string",
    "info_name": "string",
    "type": "string",
    "protocol": "string"
  },
  "model_name": "string",
  "serial_number": "string",
  "wwn": {
    "naa": "integer",
    "oui": "integer",
    "id": "integer"
  },
  "firmware_version": "string",
  "user_capacity": {
    "blocks": "integer",
    "bytes": "integer"
  },
  "logical_block_size": "integer",
  "physical_block_size": "integer",
  "rotation_rate": "integer",
  "form_factor": {
    "ata_value": "integer",
    "name": "string"
  },
  "in_smartctl_database": "boolean",
  "ata_version": {
    "string": "string",
    "major_value": "integer",
    "minor_value": "integer"
  },
  "sata_version": {
    "string": "string",
    "value": "integer"
  },
  "interface_speed": {
    "max": {
      "sata_value": "integer",
      "string": "string",
      "units_per_second": "integer",
      "bits_per_unit": "integer"
    },
    "current": {
      "sata_value": "integer",
      "string": "string",
      "units_per_second": "integer",
      "bits_per_unit": "integer"
    }
  },
  "local_time": {
    "time_t": "integer",
    "asctime": "string"
  },
  "smart_status": {
    "passed": "boolean"
  },
  "power_on_time": {
    "hours": "integer"
  },
  "power_cycle_count": "integer",
  "temperature": {
    "current": "integer"
  },
  "ata_smart_data": {
    "offline_data_collection": {
      "status": {
        "value": "integer",
        "string": "string",
        "passed": "boolean"
      },
      "completion_seconds": "integer"
    },
    "self_test": {
      "status": {
        "value": "integer",
        "string": "string",
        "remaining_percent": "integer"
      },
      "polling_minutes": {
        "short": "integer",
        "extended": "integer"
      }
    },
    "capabilities": {
      "values": ["integer"],
      "exec_offline_immediate_supported": "boolean",
      "offline_is_aborted_upon_new_cmd": "boolean",
      "offline_surface_scan_supported": "boolean",
      "self_tests_supported": "boolean",
      "conveyance_self_test_supported": "boolean",
      "selective_self_test_supported": "boolean",
      "attribute_autosave_enabled": "boolean",
      "error_logging_supported": "boolean",
      "gp_logging_supported": "boolean"
    }
  },
  "ata_sct_capabilities": {
    "value": "integer",
    "error_recovery_control_supported": "boolean",
    "feature_control_supported": "boolean",
    "data_table_supported": "boolean"
  },
  "ata_sct_temperature_history": {
    "version": "integer",
    "sampling_period_minutes": "integer",
    "logging_interval_minutes": "integer",
    "temperature": {
      "op_limit_min": "integer",
      "op_limit_max": "integer",
      "limit_min": "integer",
      "limit_max": "integer"
    },
    "size": "integer",
    "index": "integer",
    "table": ["integer"]
  },
  "ata_smart_attributes": {
    "revision": "integer",
    "table": [
      {
        "id": "integer",
        "name": "string",
        "value": "integer",
        "worst": "integer",
        "thresh": "integer",
        "when_failed": "string",
        "flags": {
          "value": "integer",
          "string": "string",
          "prefailure": "boolean",
          "updated_online": "boolean",
          "performance": "boolean",
          "error_rate": "boolean",
          "event_count": "boolean",
          "auto_keep": "boolean"
        },
        "raw": {
          "value": "integer",
          "string": "string"
        }
      }
    ]
  },
  "ata_smart_error_log": {
    "summary": {
      "revision": "integer",
      "count": "integer",
      "logged_count": "integer",
      "table": [
        {
          "error_number": "integer",
          "lifetime_hours": "integer",
          "completion_registers": {
            "error": "integer",
            "status": "integer",
            "count": "integer",
            "lba": "integer",
            "device": "integer"
          },
          "error_description": "string",
          "previous_commands": [
            {
              "registers": {
                "command": "integer",
                "features": "integer",
                "count": "integer",
                "lba": "integer",
                "device": "integer",
                "device_control": "integer"
              },
              "powerup_milliseconds": "integer",
              "command_name": "string"
            }
          ]
        }
      ]
    }
  },
  "ata_smart_self_test_log": {
    "standard": {
      "revision": "integer",
      "table": [
        {
          "type": {
            "value": "integer",
            "string": "string"
          },
          "status": {
            "value": "integer",
            "string": "string",
            "passed": "boolean"
          },
          "lifetime_hours": "integer"
        }
      ],
      "count": "integer",
      "error_count_total": "integer",
      "error_count_outdated": "integer"
    }
  },
  "ata_smart_selective_self_test_log": {
    "revision": "integer",
    "table": [
      {
        "lba_min": "integer",
        "lba_max": "integer",
        "status": {
          "value": "integer",
          "string": "string"
        }
      }
    ],
    "flags": {
      "value": "integer",
      "remainder_scan_enabled": "boolean"
    },
    "power_up_scan_resume_minutes": "integer"
  },
  "nvme_pci_vendor": {
    "id": "integer",
    "subsystem_id": "integer"
  },
  "nvme_ieee_oui_identifier": "integer",
  "nvme_total_capacity": "integer",
  "nvme_controller_id": "integer",
  "nvme_number_of_namespaces": "integer",
  "nvme_namespaces": [
    {
      "id": "integer",
      "size": {
        "blocks": "integer",
        "bytes": "integer"
      },
      "capacity": {
        "blocks": "integer",
        "bytes": "integer"
      },
      "utilization": {
        "blocks": "integer",
        "bytes": "integer"
      },
      "formatted_lba_size": "integer"
    }
  ],
  "nvme_smart_health_information_log": {
    "critical_warning": "integer",
    "temperature": "integer",
    "available_spare": "integer",
    "available_spare_threshold": "integer",
    "percentage_used": "integer",
    "data_units_read": "integer",
    "data_units_written": "integer",
    "host_reads": "integer",
    "host_writes": "integer",
    "controller_busy_time": "integer",
    "power_cycles": "integer",
    "power_on_hours": "integer",
    "unsafe_shutdowns": "integer",
    "media_errors": "integer",
    "num_err_log_entries": "integer",
    "warning_temp_time": "integer",
    "critical_comp_time": "integer"
  },
  "vendor": "string",
  "product": "string",
  "scsi_version": "string",
  "scsi_grown_defect_list": "integer",
  "scsi_error_counter_log": {
    "read": {
      "errors_corrected_by_eccfast": "integer",
      "errors_corrected_by_eccdelayed": "integer",
      "errors_corrected_by_rereads_rewrites": "integer",
      "total_errors_corrected": "integer",
      "correction_algorithm_invocations": "integer",
      "gigabytes_processed": "string",
      "total_uncorrected_errors": "integer"
    },
    "write": {
      "errors_corrected_by_eccfast": "integer",
      "errors_corrected_by_eccdelayed": "integer",
      "errors_corrected_by_rereads_rewrites": "integer",
      "total_errors_corrected": "integer",
      "correction_algorithm_invocations": "integer",
      "gigabytes_processed": "string",
      "total_uncorrected_errors": "integer"
    }
  }
}
```

#### Settings

```json
{
  "theme": "string",
  "layout": "string",
  "dashboard_display": "string",
  "dashboard_sort": "string",
  "temperature_unit": "string",
  "file_size_si_units": "boolean",
  "line_stroke": "string",
  "metrics": {
    "notify_level": "integer",
    "status_filter_attributes": "integer",
    "status_threshold": "integer",
    "repeat_notifications": "boolean"
  }
}
```
