# MDMS Schema Codes Documentation

## 📋 Complete List of MDMS Schema Codes Used in Project Factory & Excel Ingestion

### 🏛️ **HCM-ADMIN-CONSOLE Module**

#### **Core Schema Management**
- **`HCM-ADMIN-CONSOLE.adminSchema`** 📊
  - **Purpose**: V1 template generation and configuration
  - **Used In**: Project Factory V1 generation flow
  - **Location**: `project-factory/src/server/api/genericApis.ts:1379`
  - **Usage**: Template configuration for user, facility, boundary sheets
  - **Unique Identifiers**: `${type}.${campaignType}` (e.g., "user.all", "facility.all")

- **`HCM-ADMIN-CONSOLE.schemas`** 🔧
  - **Purpose**: V2 and Excel Ingestion schema definitions
  - **Used In**: 
    - Project Factory V2 generation flow
    - Excel Ingestion processing and validation
  - **Locations**: 
    - `project-factory/src/server/api/genericApis.ts:1401`
    - `excel-ingestion/src/main/java/org/egov/excelingestion/config/ProcessingConstants.java:7`
    - Multiple test files in excel-ingestion
  - **Usage**: Dynamic field definitions, validations, column configurations
  - **Unique Identifiers**: Individual schema types ("user", "facility", "boundary")

#### **Campaign Configuration**
- **`HCM-ADMIN-CONSOLE.targetConfigs`** 🎯
  - **Purpose**: Campaign target configuration and metrics
  - **Used In**: 
    - Project Factory boundary processing
    - Campaign target calculations
  - **Locations**:
    - `project-factory/src/server/processFlowClasses/boundary-processClass.ts:432`
    - `project-factory/src/server/utils/processingResultHandler.ts:277,1493`
    - `project-factory/src/server/utils/campaignUtils.ts:3735`
  - **Usage**: Dynamic target headers, target validation, resource estimation
  - **Unique Identifiers**: Project type codes

#### **Excel Processing Configuration**
- **`HCM-ADMIN-CONSOLE.excelIngestionProcess`** 📥
  - **Purpose**: Excel ingestion processing configuration
  - **Used In**: Excel Ingestion Service
  - **Location**: `excel-ingestion/src/main/java/org/egov/excelingestion/service/MDMSConfigService.java:50`
  - **Usage**: Process flow configuration, validation rules, sheet processing logic

- **`HCM-ADMIN-CONSOLE.excelIngestionGenerate`** 📤
  - **Purpose**: Excel generation configuration
  - **Used In**: Excel Ingestion Service
  - **Location**: `excel-ingestion/src/main/java/org/egov/excelingestion/service/MDMSConfigService.java:94`
  - **Usage**: Template generation rules, sheet structure definitions

#### **Communication & Templates**
- **`HCM-ADMIN-CONSOLE.emailTemplate`** 📧
  - **Purpose**: Email template configuration
  - **Used In**: Project Factory mail utilities
  - **Location**: `project-factory/src/server/utils/mailUtils.ts:30`
  - **Usage**: Campaign notification emails, processing status emails

- **`HCM-ADMIN-CONSOLE.AppLink`** 🔗
  - **Purpose**: Application link configuration
  - **Used In**: Project Factory mail utilities
  - **Location**: `project-factory/src/server/utils/mailUtils.ts:49`
  - **Usage**: Deep links in email notifications

#### **Custom Data Management**
- **`HCM-ADMIN-CONSOLE.customSheetData`** 📋
  - **Purpose**: Custom sheet data configuration
  - **Used In**: Project Factory generic utilities
  - **Location**: `project-factory/src/server/utils/genericUtils.ts:1040`
  - **Usage**: Custom data sheets, additional field configurations

#### **Microplan Support**
- **`HCM-ADMIN-CONSOLE.HierarchySchema`** 🏗️
  - **Purpose**: Hierarchy schema for microplan
  - **Used In**: Project Factory microplan integration
  - **Location**: `project-factory/src/server/utils/microplanIntergration.ts:645`
  - **Usage**: Microplan boundary hierarchy definitions

#### **Form Configuration**
- **`HCM-ADMIN-CONSOLE.${FormConfigTemplate}`** 📝
  - **Purpose**: Dynamic form template configuration
  - **Used In**: Project Factory campaign utilities
  - **Location**: `project-factory/src/server/utils/campaignUtils.ts:3033`
  - **Usage**: Dynamic form generation based on campaign type

- **`HCM-ADMIN-CONSOLE.${FormConfig}`** ⚙️
  - **Purpose**: Dynamic form configuration
  - **Used In**: Project Factory campaign utilities
  - **Locations**: 
    - `project-factory/src/server/utils/campaignUtils.ts:3034`
    - `project-factory/src/server/utils/campaignUtils.ts:3071`
  - **Usage**: Form field definitions, validation rules

### 🏢 **HCM-PROJECT-TYPES Module**

- **`HCM-PROJECT-TYPES.projectTypes`** 🏗️
  - **Purpose**: Project type definitions and configurations
  - **Used In**: 
    - Project Factory boundary processing
    - Campaign validation
  - **Locations**:
    - `project-factory/src/server/processFlowClasses/boundary-processClass.ts:170`
    - `project-factory/src/server/utils/processingResultHandler.ts:1620`
    - `project-factory/src/server/validators/campaignValidators.ts`
  - **Usage**: Campaign type validation, project configuration lookup
  - **Filters**: Project type codes
  - **MDMS V1 Structure**:
    ```json
    {
      "moduleName": "HCM-PROJECT-TYPES",
      "masterDetails": [{
        "name": "projectTypes",
        "filter": "*.code"
      }]
    }
    ```

### 🌐 **Common Masters Module**

- **`common-masters.StateInfo`** 🗺️
  - **Purpose**: State information and metadata
  - **Used In**: Project Factory campaign utilities
  - **Location**: `project-factory/src/server/utils/campaignUtils.ts:2899`
  - **Usage**: State-level configuration, boundary validation

## 📊 **MDMS API Usage Patterns**

### **MDMS V1 (Legacy)**
```json
{
  "tenantId": "pb",
  "moduleDetails": [{
    "moduleName": "HCM-ADMIN-CONSOLE",
    "masterDetails": [{
      "name": "adminSchema",
      "filter": "*.code"
    }]
  }]
}
```

### **MDMS V2 (Current)**
```json
{
  "tenantId": "pb",
  "schemaCode": "HCM-ADMIN-CONSOLE.schemas",
  "uniqueIdentifiers": ["user"],
  "filters": {
    "code": "campaignType"
  }
}
```

## 🔄 **Service Integration Matrix**

| **Service** | **MDMS Version** | **Primary Schemas** | **Purpose** |
|-------------|------------------|---------------------|-------------|
| **Project Factory V1** | V1 & V2 | `HCM-ADMIN-CONSOLE.adminSchema` | Template generation |
| **Project Factory V2** | V2 | `HCM-ADMIN-CONSOLE.schemas` | Dynamic configuration |
| **Excel Ingestion** | V2 | `HCM-ADMIN-CONSOLE.schemas` | Validation & processing |
| **Campaign Management** | V2 | `HCM-PROJECT-TYPES.projectTypes` | Campaign validation |
| **Boundary Processing** | V2 | `HCM-ADMIN-CONSOLE.targetConfigs` | Target calculations |

## 🎯 **Usage by Functionality**

### **📊 Template Generation**
- **V1**: `HCM-ADMIN-CONSOLE.adminSchema`
- **V2**: `HCM-ADMIN-CONSOLE.schemas`
- **Excel Ingestion**: `HCM-ADMIN-CONSOLE.schemas`

### **🏗️ Campaign Processing**
- Project Types: `HCM-PROJECT-TYPES.projectTypes`
- Target Configuration: `HCM-ADMIN-CONSOLE.targetConfigs`
- Form Configuration: `HCM-ADMIN-CONSOLE.${FormConfig}`

### **📥 Excel Operations**
- Processing: `HCM-ADMIN-CONSOLE.excelIngestionProcess`
- Generation: `HCM-ADMIN-CONSOLE.excelIngestionGenerate`
- Validation: `HCM-ADMIN-CONSOLE.schemas`

### **📧 Communication**
- Email Templates: `HCM-ADMIN-CONSOLE.emailTemplate`
- App Links: `HCM-ADMIN-CONSOLE.AppLink`

### **🔧 Custom Features**
- Custom Sheets: `HCM-ADMIN-CONSOLE.customSheetData`
- Microplan Hierarchy: `HCM-ADMIN-CONSOLE.HierarchySchema`
- State Info: `common-masters.StateInfo`

## 🔍 **Key Implementation Details**

### **Configuration Constants**
```java
// Excel Ingestion
public static final String MDMS_SCHEMA_CODE = "HCM-ADMIN-CONSOLE.schemas";

// Project Factory
moduleName: "HCM-ADMIN-CONSOLE"
```

### **Unique Identifier Patterns**
- **Template Types**: `"${type}.${campaignType}"` (e.g., "user.all", "facility.microplan")
- **Schema Types**: Individual identifiers ("user", "facility", "boundary")
- **Project Types**: Campaign type codes ("IRS", "MR-DN", "LLIN-mz")

### **Caching Strategy**
```typescript
// Project Factory caching key pattern
cachekey: `mdmsv2Search${tenantId}${campaignType}${type}.${campaignType}${schemaCode}`
```

## 🚀 **Migration Path**

### **V1 → V2 Evolution**
1. **Schema Change**: `adminSchema` → `schemas`
2. **API Change**: MDMS V1 → MDMS V2
3. **Structure Change**: Flat modules → Hierarchical schema codes
4. **Identifier Change**: Combined identifiers → Individual identifiers

### **Current State**
- **Project Factory**: Uses both V1 (legacy) and V2 (current)
- **Excel Ingestion**: Uses V2 exclusively
- **All New Features**: Use V2 MDMS APIs

## 📋 **Usage Checklist**

### **For New Schema Additions**
1. ✅ Use `HCM-ADMIN-CONSOLE.*` namespace for admin configurations
2. ✅ Use `HCM-PROJECT-TYPES.*` namespace for project-specific configurations
3. ✅ Use MDMS V2 APIs for all new implementations
4. ✅ Follow unique identifier patterns
5. ✅ Add appropriate caching keys
6. ✅ Include proper error handling

### **For Schema Modifications**
1. ✅ Maintain backward compatibility where possible
2. ✅ Update both services if schema is shared
3. ✅ Test with different campaign types
4. ✅ Verify caching behavior
5. ✅ Update documentation

## 🔧 **Troubleshooting**

### **Common Issues**
1. **Cache Misses**: Check caching key patterns
2. **Schema Not Found**: Verify schema code spelling and tenant configuration
3. **Filter Failures**: Ensure filter syntax matches MDMS V2 format
4. **Type Mismatches**: Validate unique identifier patterns

### **Debug Commands**
```bash
# Check MDMS V2 response
curl -X POST "http://mdms-v2/mdms/v2/_search" \
  -d '{"MdmsCriteria": {"tenantId": "pb", "schemaCode": "HCM-ADMIN-CONSOLE.schemas"}}'

# Verify schema codes in use
grep -r "HCM-ADMIN-CONSOLE\." ./src/
grep -r "HCM-PROJECT-TYPES\." ./src/
```

This comprehensive documentation covers all MDMS schema codes used across both Project Factory and Excel Ingestion services, their purposes, locations, and usage patterns.
