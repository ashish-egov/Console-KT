# Important Project Factory Utility Functions

## 🚀 Core Generic Operations

### GenericUtils
- **`throwError(module, status, code, description)`** - Centralized error handling with status codes
- **`sendResponse(response, responseBody, req, code)`** - Standard response formatter with ResponseInfo
- **`replicateRequest(originalRequest, requestBody, requestQuery)`** - Deep clone requests safely
- **`capitalizeFirstLetter(str)`** - Safe string capitalization with null checks
- **`getErrorResponse(code, message, description)`** - Error response object constructor
- **`getResponseInfo(code)`** - ResponseInfo metadata with timestamps
- **`trimError(errorMessage)`** - Clean error message formatting

## 📊 Excel Operations & File Management

### ExcelUtils
- **`getNewExcelWorkbook()`** - Create new ExcelJS workbook instance
- **`getExcelWorkbookFromFileURL(fileUrl, sheetName?)`** - Load workbook from file URL with validation
- **`validateFileMetaDataViaFileUrl(fileUrl, expectedLocale, expectedCampaignId, action)`** - File metadata validation
- **`validateFileMetadata(workbook, expectedLocale, expectedCampaignId)`** - Campaign metadata validation
- **`enrichTemplateMetaData(workbook, locale, campaignId)`** - Add metadata to Excel templates
- **`getLocaleFromWorkbook(workbook)`** - Extract locale from Excel metadata
- **`updateFontNameToRoboto(worksheet)`** - Standardize font across worksheets
- **`formatWorksheet(worksheet, data, headerSet)`** - Apply standard formatting
- **`addDataToSheet(worksheet, data, startRow?)`** - Populate sheet with data efficiently
- **`protectSheet(worksheet, password?)`** - Lock worksheet with password protection

## 🌐 Localization & Translation

### LocalisationUtils
- **`getLocaleFromRequest(request)`** - Extract locale from RequestInfo.msgId
- **`getLocaleFromRequestInfo(RequestInfo)`** - Extract locale from RequestInfo object
- **`getLocalisationModuleName(hierarchyType)`** - Generate module name for MDMS
- **`getTransformedLocale(label)`** - Transform label to locale format (uppercase, underscore)
- **`convertLocalisationResponseToMap(messages)`** - Convert localisation array to key-value map

## 🗂️ Campaign Management

### CampaignUtils
- **`getCampaignSearchResponse(request, campaignId)`** - Fetch campaign details by ID
- **`checkIfSourceIsMicroplan(campaignDetails)`** - Detect microplan campaigns
- **`getConfigurableColumnHeadersBasedOnCampaignType(campaignType)`** - Dynamic headers by campaign type
- **`getDifferentTabGeneratedBasedOnConfig(campaignType)`** - Generate sheet tabs configuration
- **`getLocalizedName(code, localizationMap, fallback?)`** - Get localized display names
- **`getLocalizedNameOnlyIfMessagePresent(code, localizationMap)`** - Conditional localization

## 🌍 Boundary & Geographic Operations

### BoundaryUtils
- **`getBoundaryColumnName()`** - Get boundary column name from config
- **`getBoundaryTabName()`** - Get boundary tab name from config
- **`getLatLongMapForBoundaryCodes(request, boundaryCodeList)`** - Fetch lat/long coordinates for boundaries
- **`getBoundaryCodeAndBoundaryTypeMapping(boundaryData)`** - Create boundary code mappings
- **`validateBoundaryOfResources(boundaryData, campaignDetails)`** - Validate boundary assignments

## 🔄 Data Transformation & Processing

### TransFormUtil (DataTransformer Class)
- **`transform(rows)`** - Bulk transformation of row data using JSONPath configurations
- **`transformSingle(row)`** - Single row transformation with field mapping
- **`resolveField(fieldDescriptor, row)`** - Resolve field values with templates and mappings
- **`assignByPath(object, path, value)`** - Set nested object properties via JSONPath
- **`transformEmployee(data, config)`** - Employee-specific transformations
- **`transformBulkEmployee(data, config)`** - Bulk employee processing
- **`transformBulkFacility(data, config)`** - Bulk facility processing

## 🎯 Generation & Template Management

### GenerateUtils
- **`areBoundariesSame(existingBoundaries, currentBoundaries)`** - Compare boundary configurations
- **`isCampaignTypeSame(request)`** - Compare campaign types for updates
- **`callExcelIngestionService(requestBody)`** - Trigger Excel ingestion service
- **`callGenerateIfBoundariesOrCampaignTypeDiffer(request)`** - Conditional template regeneration
- **`isGenerationTriggerNeeded(campaignDetails)`** - Determine if generation is required
- **`extractProperties(object)`** - Extract key properties for comparison

## 🏥 Facility Management & Mapping

### FacilityMappingUtils
- **`startFacilityMappingAndDemapping(campaignDetails, userUuid)`** - Execute facility mapping operations
- **`startFacilityMapping(campaignDetails, userUuid)`** - Map facilities to projects
- **`startFacilityDemapping(campaignDetails, userUuid)`** - Remove facility mappings
- **`createProjectFacility(requestBody)`** - Create project-facility relationships
- **`validateFacilityAssignments(facilityData)`** - Validate facility boundary assignments

## 👥 User Management & Processing

### UserMappingUtils
- **`startUserMappingAndDemapping(campaignDetails, userUuid)`** - User role assignment operations
- **`processUserData(userData, campaignDetails)`** - Transform user data for campaigns
- **`generateUserPassword()`** - Generate secure user passwords
- **`createUniqueUserNameViaIdGen(tenantId, count)`** - Generate unique usernames
- **`validateUserRoleAssignments(userData)`** - Validate user role configurations

## 🔐 Security & Encryption

### CryptUtils
- **`encryptPassword(password)`** - Encrypt passwords securely
- **`decryptPassword(encryptedPassword)`** - Decrypt passwords
- **`generateSecureToken()`** - Generate secure authentication tokens
- **`hashData(data)`** - Hash sensitive data

## 📨 Communication & Messaging

### MailUtils
- **`sendCampaignNotification(campaignDetails, recipients)`** - Send campaign notifications
- **`sendProcessingCompleteEmail(campaignDetails, status)`** - Processing completion emails
- **`sendErrorNotification(error, context)`** - Error notification emails
- **`formatEmailTemplate(template, data)`** - Template-based email formatting

## ⚡ Performance & Optimization

### RedisUtils
- **`setCacheData(key, data, expiration?)`** - Cache data with TTL
- **`getCacheData(key)`** - Retrieve cached data
- **`deleteCacheData(key)`** - Remove cached data
- **`clearCachePattern(pattern)`** - Clear cache by pattern

### GzipHandler
- **`compressData(data)`** - Compress large data objects
- **`decompressData(compressedData)`** - Decompress data
- **`compressFile(filePath)`** - Compress files for storage

## 🎯 Target & Resource Management

### TargetUtils
- **`generateDynamicTargetHeaders(campaignType, config)`** - Create dynamic target columns
- **`isDynamicTargetTemplateForProjectType(projectType)`** - Check if dynamic targets needed
- **`calculateTargetMetrics(targetData)`** - Calculate target statistics
- **`validateTargetData(targetData, schema)`** - Validate target configurations

### ResourceMappingUtils
- **`startResourceMapping(campaignDetails, userUuid)`** - Map resources to projects
- **`validateResourceAllocations(resourceData)`** - Validate resource assignments
- **`calculateResourceRequirements(projectData)`** - Calculate resource needs

## 🔄 Processing & Workflow

### ProcessingResultHandler
- **`handleProcessingSuccess(result, campaignDetails)`** - Handle successful processing
- **`handleProcessingFailure(error, campaignDetails)`** - Handle processing failures
- **`updateProcessingStatus(processId, status)`** - Update processing status
- **`notifyProcessingComplete(campaignDetails, result)`** - Notify completion

### TaskUtils
- **`createProcessingTask(taskData)`** - Create background processing tasks
- **`updateTaskStatus(taskId, status)`** - Update task status
- **`getTaskProgress(taskId)`** - Get task progress information
- **`cancelTask(taskId)`** - Cancel running tasks

## 🔍 Microplan Integration

### MicroplanUtils
- **`isMicroplanRequest(campaignDetails)`** - Detect microplan campaigns
- **`getUserDataFromMicroplanSheet(sheetData)`** - Extract user data from microplan
- **`getRolesForMicroplan(campaignType)`** - Get microplan-specific roles
- **`getReadMeConfigForMicroplan(config)`** - Generate microplan readme configuration
- **`changeCreateDataForMicroplan(data)`** - Transform data for microplan creation
- **`lockSheet(worksheet, protection)`** - Apply microplan sheet protection

## 📋 Batch Processing

### MappingBatchHandler
- **`processBatchMapping(batchData, campaignDetails)`** - Process mapping operations in batches
- **`validateBatchData(batchData, schema)`** - Validate batch data before processing
- **`splitIntoBatches(data, batchSize)`** - Split large datasets into manageable batches
- **`handleBatchErrors(errors, batchId)`** - Handle batch processing errors

### UserBatchHandler
- **`processBatchUsers(userBatch, campaignDetails)`** - Process user batches
- **`validateUserBatch(userBatch)`** - Validate user batch data
- **`createUsersInBatch(userBatch)`** - Create multiple users efficiently

### FacilityBatchHandler
- **`processBatchFacilities(facilityBatch, campaignDetails)`** - Process facility batches
- **`validateFacilityBatch(facilityBatch)`** - Validate facility batch data
- **`createFacilitiesInBatch(facilityBatch)`** - Create multiple facilities efficiently

## 🔄 Campaign Updates & Ongoing Operations

### OnGoingCampaignUpdateUtils
- **`buildSearchCriteria(campaignDetails, filters)`** - Build search criteria for updates
- **`checkAndGiveIfParentCampaignAvailable(campaignId)`** - Check parent campaign existence
- **`getCreatedResourceIds(campaignDetails, resourceType)`** - Get created resource IDs
- **`modifyProcessedSheetData(sheetData, modifications)`** - Modify processed sheet data
- **`getColumnIndexByHeader(worksheet, headerName)`** - Find column index by header name
- **`hideColumnsOfProcessedFile(worksheet, columnsToHide)`** - Hide specific columns
- **`unhideColumnsOfProcessedFile(worksheet, columnsToShow)`** - Show hidden columns
- **`freezeUnfreezeColumnsForProcessedFile(worksheet, config)`** - Apply column freezing

## 🔧 Configuration & Utility Helpers

### EnrichProcessConfigUtil
- **`enrichProcessConfig(config, campaignDetails)`** - Enrich processing configuration
- **`validateProcessConfig(config)`** - Validate process configuration
- **`mergeConfigs(baseConfig, overrideConfig)`** - Merge configuration objects
- **`getConfigByType(configType, campaignType)`** - Get configuration by type

### PollUtils
- **`pollForCompletion(processId, maxAttempts?)`** - Poll for process completion
- **`checkProcessStatus(processId)`** - Check individual process status
- **`waitForAllProcesses(processIds)`** - Wait for multiple processes

## ⚠️ Error Handling & Monitoring

### CampaignFailureHandler
- **`handleCampaignFailure(error, campaignDetails)`** - Handle campaign processing failures
- **`rollbackCampaignChanges(campaignId)`** - Rollback failed campaign changes
- **`notifyFailure(error, campaignDetails, recipients)`** - Notify stakeholders of failures
- **`logFailureDetails(error, context)`** - Log detailed failure information

## 🧪 Usage Examples

### Basic Excel Operations
```typescript
// Create and populate Excel workbook
const workbook = getNewExcelWorkbook();
const worksheet = workbook.addWorksheet('Data');
await addDataToSheet(worksheet, data);
updateFontNameToRoboto(worksheet);
```

### Campaign Processing
```typescript
// Process campaign with transformations
const transformedData = await dataTransformer.transform(rawData);
await startFacilityMapping(campaignDetails, userUuid);
const result = await handleProcessingSuccess(transformedData, campaignDetails);
```

### Localization
```typescript
// Get localized content
const locale = getLocaleFromRequest(request);
const localizationMap = convertLocalisationResponseToMap(messages);
const localizedName = getLocalizedName(code, localizationMap);
```

### Boundary Operations
```typescript
// Process boundary data
const latLongMap = await getLatLongMapForBoundaryCodes(request, boundaryCodeList);
const boundaryMapping = getBoundaryCodeAndBoundaryTypeMapping(boundaryData);
```

## 🎯 Key Design Patterns

1. **Error-First Design**: All utilities use throwError() for consistent error handling
2. **Request Replication**: Use replicateRequest() for safe request cloning
3. **Batch Processing**: Large datasets processed in configurable batches
4. **Caching**: Redis integration for performance optimization
5. **Async/Await**: Modern async patterns throughout utilities
6. **Type Safety**: TypeScript interfaces for data contracts
7. **Configuration Driven**: Utilities adapt based on campaign type and configuration
8. **Microplan Support**: Special handling for microplan campaign workflows

## 📊 Performance Considerations

- **Batch Size**: Default batch sizes optimized for memory usage
- **Caching**: 30-minute TTL for frequently accessed data
- **Compression**: Large files automatically compressed
- **Connection Pooling**: Database connections efficiently managed
- **Memory Management**: Large datasets streamed rather than loaded entirely

These utilities provide comprehensive functionality for campaign management, data processing, Excel operations, and system integration within the Project Factory service.
