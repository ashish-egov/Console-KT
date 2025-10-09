# Microplan Integration Documentation

## 🎯 Overview

Project Factory's microplan integration is a comprehensive solution that uses **V1 APIs** for facility and user generation, processing, and fetching. This integration provides seamless communication with the microplan service.

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Project       │    │   Microplan     │    │   Campaign      │
│   Factory       │◄──►│   Service       │◄──►│   Service       │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         ▲                       ▲                       ▲
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Excel         │    │   Plan Service  │    │   Census        │
│   Generation    │    │   APIs          │    │   Service       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🎲 Core Detection Functions

### **1. Microplan Request Detection**

#### **`checkIfSourceIsMicroplan(campaignDetails)`**
- **Purpose**: Detect microplan source from campaign object
- **Location**: `utils/campaignUtils.ts`
- **Input**: Campaign details object
- **Output**: Boolean (true if microplan)
- **Logic**:
  ```typescript
  const isSourceMicroplan = campaignDetails?.additionalDetails?.source === 'microplan';
  return isSourceMicroplan;
  ```

#### **`isMicroplanRequest(request)`**
- **Purpose**: Identify microplan campaign from request
- **Location**: `utils/microplanUtils.ts`
- **Input**: HTTP request object
- **Output**: Promise<boolean>
- **Implementation**:
  ```typescript
  export async function isMicroplanRequest(request: any): Promise<boolean> {
    const campaignId = request?.query?.campaignId || request?.body?.ResourceDetails?.campaignId;
    
    // Direct microplan check
    if (campaignId == "microplan") {
      return true;
    }
    
    // Campaign search-based check
    const responseFromCampaignSearch = await getCampaignSearchResponse(request);
    const campaignObject = responseFromCampaignSearch?.CampaignDetails?.[0];
    return checkIfSourceIsMicroplan(campaignObject);
  }
  ```

## 🚀 Generation & Template Functions

### **Template Generation for Microplan**

#### **Flow Overview**:
1. **Detection**: Check if request is microplan-related
2. **Template Type**: Determine facility/user template generation
3. **V1 Integration**: Use V1 APIs for template creation
4. **Microplan Specific**: Apply microplan-specific configurations

#### **Key Generation Functions**:

#### **`callGenerateIfBoundariesOrCampaignTypeDiffer(request)`**
- **Purpose**: Conditional generation trigger for microplan
- **Location**: `utils/generateUtils.ts`
- **Microplan Logic**:
  ```typescript
  const isMicroplan = checkIfSourceIsMicroplan(campaignDetails);
  
  if (isMicroplan) {
    // For microplan, trigger all three types
    const types = ["boundary", "facilityWithBoundary"];
    for (const t of types) {
      const newRequestToGenerate = {
        ...request,
        query: { ...request.query, type: t, tenantId, hierarchyType, locale, useruuid }
      };
      await processGenerate(newRequestToGenerate);
    }
  }
  ```

#### **`generateDynamicTargetHeaders(request, campaignObject)`**
- **Purpose**: Dynamic target headers for microplan campaigns
- **Location**: `utils/targetUtils.ts`
- **Microplan Check**:
  ```typescript
  const isSourceMicroplan = checkIfSourceIsMicroplan(campaignObject);
  
  if (isDynamicTargetTemplateForProjectType(campaignObject?.projectType) && 
      campaignObject.deliveryRules && 
      campaignObject.deliveryRules.length > 0 && 
      !isSourceMicroplan) {
    // Regular campaign logic
  } else {
    // Microplan-specific logic
    headerColumnsAfterHierarchy = getConfigurableColumnHeadersBasedOnCampaignType(campaignObject?.projectType, localizationMap);
  }
  ```

## 📊 Data Processing Functions

### **User Data Processing**

#### **`getUserDataFromMicroplanSheet(request, fileStoreId, tenantId, createAndSearchConfig, localizationMap)`**
- **Purpose**: Extract user data from microplan Excel sheet
- **Location**: `utils/microplanUtils.ts`
- **Process Flow**:
  1. **File Download**: Download Excel file from FileStore
  2. **Role Mapping**: Fetch microplan roles via MDMS
  3. **Sheet Processing**: Process multiple sheets per role
  4. **Data Consolidation**: Phone number-based user consolidation
  5. **Validation**: User data validation and consistency check

- **Implementation**:
  ```typescript
  export async function getUserDataFromMicroplanSheet(request: any, fileStoreId: any, tenantId: any, createAndSearchConfig: any, localizationMap?: { [key: string]: string }) {
    // Download file from FileStore
    const fileResponse = await httpRequest(`${config.host.filestore}${config.paths.filestore}/url`, {}, { tenantId, fileStoreIds: fileStoreId }, "get");
    
    // Get roles for microplan
    const rolesForMicroplanWithCode = await getRolesForMicroplan(tenantId, localizationMap, true);
    const rolesCodeMapping = rolesForMicroplanWithCode.reduce((acc: any, role: any) => {
      acc[role.role] = role.code;
      return acc;
    }, {});
    
    // Process each sheet based on role
    const userMapping: any = {};
    for (const sheetName of Object.keys(rolesCodeMapping)) {
      const dataOfSheet = filterData(await getSheetData(fileResponse?.fileStoreIds?.[0]?.url, sheetName, true, undefined, localizationMap));
      
      for (const user of dataOfSheet) {
        user.role = rolesCodeMapping?.[sheetName];
        user["!sheet#name!"] = sheetName;
        
        // Consolidate users by phone number
        const phoneNumberKey = getLocalizedName("HCM_ADMIN_CONSOLE_USER_PHONE_NUMBER_MICROPLAN", localizationMap);
        if (!userMapping[user[phoneNumberKey]]) {
          userMapping[user[phoneNumberKey]] = [user];
        } else {
          userMapping[user[phoneNumberKey]].push(user);
        }
      }
    }
    
    return getAllUserData(request, userMapping, localizationMap);
  }
  ```

#### **`getAllUserData(request, userMapping, localizationMap)`**
- **Purpose**: Create consolidated data from user mapping
- **Validation Steps**:
  1. **Consistency Check**: Name/email consistency for same phone number
  2. **National Duplicacy**: Check for role conflicts
  3. **Data Consolidation**: Convert multiple roles to comma-separated format

### **Facility Data Processing**

#### **`changeCreateDataForMicroplan(request, element, rowData, latLongColumnsList, localizationMap)`**
- **Purpose**: Modify facility data according to microplan requirements
- **Location**: `utils/microplanUtils.ts`
- **Features**:
  1. **Storage Capacity**: Facility capacity handling
  2. **Geolocation**: Latitude/Longitude extraction
  3. **Active Status**: Facility usage status management
  4. **Data Enrichment**: Additional facility details enrichment

- **Implementation**:
  ```typescript
  export function changeCreateDataForMicroplan(request: any, element: any, rowData: any, latLongColumnsList: string[], localizationMap?: any) {
    const type = request?.body?.ResourceDetails?.type;
    
    if (type == 'facility') {
      const projectType = request?.body?.projectTypeCode;
      const facilityCapacityColumn = getLocalizedName(`HCM_ADMIN_CONSOLE_FACILITY_CAPACITY_MICROPLAN_${projectType}`, localizationMap);
      
      // Handle facility capacity
      if(!rowData[facilityCapacityColumn]){
        element.storageCapacity = 0;
      } else if (rowData[facilityCapacityColumn] >= 0) {
        element.storageCapacity = rowData[facilityCapacityColumn];
      }
      
      // Extract geo-coordinates
      const latitude = getLatitudeFromData(rowData, latLongColumnsList, localizationMap);
      const longitude = getLongitudeFromData(rowData, latLongColumnsList, localizationMap);
      
      if(latitude != null) element.latitude = latitude;
      if(longitude != null) element.longitude = longitude;
      
      // Handle active facilities for microplan
      const activeColumnName = createAndSearch?.[request?.body?.ResourceDetails?.type]?.activeColumnName ? 
        getLocalizedName(createAndSearch?.[request?.body?.ResourceDetails?.type]?.activeColumnName, localizationMap) : null;
        
      if (activeColumnName && rowData[activeColumnName] == usageColumnStatus.active) {
        request.body.facilityDataForMicroplan = request.body.facilityDataForMicroplan || [];
        request.body.facilityDataForMicroplan.push({ ...rowData, facilityDetails: element });
      }
    }
  }
  ```

## 📡 Microplan Fetch Operations

### **Facility Data Fetch**

#### **`fetchFacilityData(request, localizationMap)`**
- **Purpose**: Fetch facility data from microplan and update Excel template
- **Location**: `utils/microplanIntergration.ts`
- **Process Flow**:
  1. **Schema Fetch**: Fetch facility admin schema
  2. **Plan Facility Search**: Fetch plan-facility mapping
  3. **Template Download**: Download generated facility template
  4. **Data Mapping**: Map facility data to template
  5. **Validation**: Validate updated template
  6. **Campaign Update**: Update campaign resources

- **Implementation**:
  ```typescript
  export const fetchFacilityData = async (request: any, localizationMap: any) => {
    const { tenantId, planConfigurationId, campaignId } = request.body.MicroplanDetails;
    
    // Get facility admin schema
    const facilityAdminSchema = await callMdmsTypeSchema(tenantId, true, "facility");
    const localizedHeadersMap = getLocalizedHeadersMapForFacility(
      facilityAdminSchema.descriptionToFieldMap, 
      localizationMap
    );
    
    // Search plan facilities
    const planFacilityResponse = await searchPlanFacility(planConfigurationId, tenantId);
    const facilityBoundaryMap = getPlanFacilityMapByFacilityId(planFacilityResponse);
    
    // Get generated template
    const generatedFacilityTemplateFileStoreId = await getTheGeneratedResource(
      campaignId, tenantId, "facilityWithBoundary", request.body.CampaignDetails?.hierarchyType, request?.body
    );
    
    // Download and update workbook
    const fileUrl = await fetchFileFromFilestore(generatedFacilityTemplateFileStoreId, tenantId);
    const workbook = await getExcelWorkbookFromFileURL(fileUrl, getLocalizedName(config?.facility?.facilityTab, localizationMap));
    
    // Update facility data
    const updatedWorksheet = await findAndChangeFacilityData(
      workbook.getWorksheet(getLocalizedName(config?.facility?.facilityTab, localizationMap)),
      facilityBoundaryMap,
      localizedHeadersMap
    );
    
    // Upload updated file
    const responseData = await createAndUploadFile(workbook, request);
    
    // Validate and update campaign
    const polledResponseOfDataCreate = await validateSheet(request, tenantId, "facility", responseData?.[0]?.fileStoreId, campaignId, request.body.CampaignDetails.hierarchyType);
    await updateCampaignDetailsAfterSearch(request, polledResponseOfDataCreate?.[0], "facility");
  };
  ```

### **User Data Fetch**

#### **`fetchUserData(request, localizationMap)`**
- **Purpose**: Fetch user data from microplan and update Excel template
- **Process Flow**:
  1. **Role Mapping**: Fetch user role mapping from MDMS
  2. **Hierarchy Schema**: Fetch console hierarchy schema
  3. **Plan Search**: Search plan data
  4. **Boundary Information**: Fetch campaign boundaries
  5. **User Consolidation**: Consolidate user roles boundary-wise
  6. **Template Update**: Modify user template with updated data

### **Target Data Fetch**

#### **`fetchTargetData(request, localizationMap)`**
- **Purpose**: Fetch target values from microplan census data
- **Process Flow**:
  1. **User Role Mapping**: Fetch target column mapping
  2. **Plan Census Search**: Search census data
  3. **Target Mapping**: Map census data to target template
  4. **Template Update**: Update target values

## 🔄 Microplan APIs Integration

### **Plan Service APIs**

#### **`searchPlanFacility(planConfigId, tenantId)`**
- **Purpose**: Search facilities for plan configuration
- **Location**: `api/microplanApis.ts`
- **Endpoint**: `/plan-service/plan/facility/_search`
- **Response**: PlanFacility array with facility-boundary mappings

#### **`searchPlan(planConfigId, tenantId, limit)`**
- **Purpose**: Search plan configuration details
- **Endpoint**: `/plan-service/plan/_search`
- **Response**: Plan array with resources and census data

#### **`searchPlanCensus(planConfigId, tenantId, limit)`**
- **Purpose**: Search census data for plan
- **Endpoint**: `/census-service/census/_search`
- **Response**: Census array with population and target data

#### **`searchPlanConfig(planConfigId, tenantId)`**
- **Purpose**: Fetch plan configuration details
- **Endpoint**: `/plan-service/config/_search`
- **Response**: PlanConfiguration details

### **Plan Facility Creation**

#### **`createPlanFacilityForMicroplan(request, localizationMap)`**
- **Purpose**: Create plan-facility mapping for microplan
- **Process**:
  1. **Plan Config Search**: Fetch plan configuration details
  2. **Facility Data Processing**: Process active facilities
  3. **Plan Facility Object**: Create plan facility object
  4. **Kafka Production**: Send plan facility data to Kafka topic

## 🎛️ MDMS Schema Integration

### **Microplan-Specific MDMS Schemas**

#### **`hcm-microplanning.rolesForMicroplan`**
- **Purpose**: Fetch available roles for microplan
- **Usage**: Create role-based sheets for user sheet generation
- **Function**: `getRolesForMicroplan(tenantId, localizationMap, fetchWithRoleCodes)`

#### **`HCM-ADMIN-CONSOLE.ReadMeConfig`**
- **Purpose**: ReadMe configuration for microplan
- **Usage**: Generate microplan-specific instructions for ReadMe sheet
- **Function**: `getReadMeConfigForMicroplan(request)`

#### **`HCM-ADMIN-CONSOLE.microplanIntegration`**
- **Purpose**: User role mapping configuration for microplan
- **Usage**: Map census data to user roles
- **Function**: `fetchUserRoleMappingFromMDMS(tenantId)`

#### **`HCM-ADMIN-CONSOLE.HierarchySchema`**
- **Purpose**: Microplan hierarchy schema for console
- **Usage**: User consolidation logic for boundary hierarchy
- **Function**: Used in `fetchUserData()` for boundary filtering

## 🔐 Sheet Protection & Locking

### **`lockSheet(request, workbook)`**
- **Purpose**: Apply appropriate locking for microplan sheets
- **Location**: `utils/microplanUtils.ts`
- **Logic**:
  ```typescript
  export function lockSheet(request: any, workbook: any) {
    if (request?.body?.ResourceDetails?.type == 'create') {
      lockAll(workbook);  // Complete lock for create mode
    } else {
      lockTillStatus(workbook);  // Lock till status column for update mode
    }
  }
  ```

### **`lockWithConfig(sheet)`**
- **Purpose**: Apply configuration-based locking
- **Features**:
  - Configurable row/column limits
  - Password-based protection
  - Selective cell unlocking

## ✅ Validation Functions

### **Microplan-Specific Validations**

#### **`validateUserForMicroplan(data, sheetName, request, errorMap, newSchema, rowMapping, localizationMap)`**
- **Purpose**: Comprehensive validation for microplan user data
- **Location**: `validators/microplanValidators.ts`
- **Validations**:
  1. **Phone Number**: 10-digit numeric validation
  2. **Email**: Email format validation
  3. **Name**: Length and alphabetic character validation
  4. **Uniqueness**: Schema-based unique field validation

#### **`validatePhoneNumberSheetWise(datas, localizationMap, rowMapping)`**
- **Purpose**: Sheet-wise phone number validation
- **Rules**:
  - Exactly 10 digits
  - Only numeric characters
  - Mandatory field validation

#### **`validateEmailSheetWise(datas, localizationMap, rowMapping)`**
- **Purpose**: Email format validation
- **Rules**: Regex-based email format checking

#### **`validateExtraBoundariesForMicroplan(request, dataFromSheet, localizationMap)`**
- **Purpose**: Extra boundary validation for microplan
- **Logic**: Validate sheet boundaries against campaign boundaries

## 🔄 Data Transformation Functions

### **User Data Consolidation**

#### **`consolidateUserRoles(userBoundaryMap, boundaryWithChildrensMap)`**
- **Purpose**: Consolidate user roles boundary-wise
- **Logic**: Aggregate child boundary roles for parent boundaries

#### **`getUserRoleMapWithBoundaryCode(planFacilityArray, userRoleMapping)`**
- **Purpose**: Create user role mapping from plan facility data
- **Output**: Boundary code-wise user role counts

### **Facility Data Transformation**

#### **`findAndChangeFacilityData(worksheet, mappingData, headersMap)`**
- **Purpose**: Update facility worksheet with microplan data
- **Process**:
  1. **Header Mapping**: Identify column headers
  2. **Data Mapping**: Update service boundaries against facility codes
  3. **Status Update**: Set active/inactive status
  4. **Missing Facilities**: Add new facilities to sheet

### **Target Data Transformation**

#### **`findAndChangeTargetData(worksheet, mappingData, headers, localizationMap)`**
- **Purpose**: Update target worksheet with census data
- **Process**: Extract target values from census data and populate appropriate columns

## 🔧 Configuration & Utils

### **Microplan Configuration**

#### **Environment Variables**:
```bash
# Microplan Service Configuration
PLAN_SERVICE_HOST=http://microplan-service:8080
CENSUS_SERVICE_HOST=http://census-service:8080

# Kafka Topics
KAFKA_SAVE_PLAN_FACILITY_TOPIC=save-plan-facility

# Phone Number Configuration
USER_PHONE_NUMBER_LENGTH=10
```

#### **Localization Keys**:
```typescript
// Microplan-specific localization keys
"HCM_ADMIN_CONSOLE_USER_NAME_MICROPLAN"
"HCM_ADMIN_CONSOLE_USER_EMAIL_MICROPLAN"
"HCM_ADMIN_CONSOLE_USER_PHONE_NUMBER_MICROPLAN"
"HCM_ADMIN_CONSOLE_FACILITY_CAPACITY_MICROPLAN_${projectType}"
"HCM_ADMIN_CONSOLE_FACILITY_FIXED_POST_MICROPLAN"
"HCM_ADMIN_CONSOLE_RESIDING_BOUNDARY_CODE_MICROPLAN"
```

## 🚀 Usage Examples

### **1. User Data Processing for Microplan**
```typescript
// Check if request is microplan
const isMicroplan = await isMicroplanRequest(request);

if (isMicroplan) {
  // Process user data from microplan sheet
  const userData = await getUserDataFromMicroplanSheet(
    request, 
    fileStoreId, 
    tenantId, 
    createAndSearchConfig, 
    localizationMap
  );
  
  // Apply microplan-specific validations
  validateUserForMicroplan(
    userData, 
    sheetName, 
    request, 
    errorMap, 
    schema, 
    rowMapping, 
    localizationMap
  );
}
```

### **2. Facility Data Fetch from Microplan**
```typescript
// Set microplan details in request
request.body.MicroplanDetails = {
  tenantId: campaignDetails.tenantId,
  planConfigurationId: microplanId,
  campaignId: campaignDetails.id
};

// Fetch and update facility data
await fetchFacilityData(request, localizationMap);
```

### **3. Plan Facility Creation**
```typescript
// Create plan facility for microplan
if (request?.body?.ResourceDetails?.type == 'facility' && 
    request?.body?.ResourceDetails?.additionalDetails?.source == 'microplan') {
  
  await createPlanFacilityForMicroplan(request, localizationMap);
}
```

## 🎯 Key Features

### **1. Multi-Sheet User Processing**
- Role-based sheet generation
- Phone number-based user consolidation
- Cross-sheet consistency validation
- National vs local role conflict detection

### **2. Dynamic Facility Integration**
- Service boundary mapping
- Geolocation support
- Capacity management
- Active/Inactive status handling

### **3. Target Data Integration**
- Census data-based target calculation
- Dynamic header generation
- Boundary-wise target mapping
- Project type-specific target columns

### **4. Comprehensive Validation**
- Microplan-specific validation rules
- Phone number format validation
- Email format validation
- Boundary validation
- Schema-based field validation

### **5. Excel Protection**
- Mode-based locking (create vs update)
- Configuration-driven protection
- Status column-based locking
- Password protected sheets

## 🔍 Error Handling

### **Common Error Scenarios**:
1. **Plan Configuration Not Found**: Invalid or missing plan ID
2. **Facility Mapping Missing**: Facility code not found in microplan
3. **User Role Conflicts**: Same user assigned conflicting roles
4. **Boundary Mismatch**: Campaign boundaries and sheet boundaries mismatch
5. **Validation Failures**: Phone/email format validation failures

### **Error Resolution**:
- Detailed error messages with localization support
- Row-wise error mapping for Excel sheets
- Graceful fallback mechanisms
- Comprehensive logging for debugging

## 📊 Performance Considerations

### **Optimization Techniques**:
1. **Batch Processing**: Process large datasets in chunks
2. **Caching**: Cache MDMS responses and file downloads
3. **Parallel Processing**: Process multiple sheets in parallel
4. **Memory Management**: Streaming approach for large Excel files
5. **Connection Pooling**: Connection reuse for microplan service calls

## 🎉 Benefits

### **1. Seamless Integration**
- Tight integration between Project Factory and Microplan service
- Unified Excel-based interface for users
- Consistent data flow and validation

### **2. Flexible Architecture**
- V1 API support for backward compatibility
- Configurable role mappings
- Dynamic template generation

### **3. Comprehensive Validation**
- Multi-level validation (schema, business rules, format)
- Real-time error feedback
- Localized error messages

### **4. Robust Error Handling**
- Graceful error recovery
- Detailed error reporting
- User-friendly error messages

This comprehensive microplan integration documentation covers all generation, processing, and fetching operations in detail. All functions use V1 APIs and provide seamless integration with the microplan service.
