# AGENTS.md - Project Development Log

## Overview
This document tracks the development progress of the SpringBootB01 project, a Spring Boot board application with file upload, reply system, and comprehensive search functionality.

## Project Information
- **Project Name**: SpringBootB01 (Spring Boot 실습 프로젝트)
- **Framework**: Spring Boot 2.7.3
- **Java Version**: 11
- **Database**: MariaDB
- **Build Tool**: Gradle

## Latest Updates (as of 2024-11-21)

### Initial Project Setup
Complete Spring Boot board application with full CRUD operations, image upload, and reply system.

#### Core Technologies
- **Spring Boot 2.7.3** - Main application framework
- **Spring Data JPA** - Data persistence layer
- **QueryDSL 5.0.0** - Type-safe query construction
- **Thymeleaf 3.x** - Server-side template engine
- **Thymeleaf Layout Dialect 3.1.0** - Template layout management
- **MariaDB** - Relational database
- **Lombok** - Boilerplate code reduction
- **ModelMapper 3.1.0** - Entity-DTO mapping
- **Springfox 3.0.0** - Swagger API documentation
- **Thumbnailator 0.4.16** - Image thumbnail generation

#### Project Architecture

**Domain Layer**
- `BaseEntity` - Base entity with audit fields (regDate, modDate)
- `Board` - Main board entity with title, content, writer
  - One-to-Many relationship with BoardImage
  - Cascade operations for image management
  - Orphan removal for image cleanup
  - Batch fetching optimization (size=20)
- `BoardImage` - Board image attachment entity
  - UUID-based file identification
  - Ordered image storage
- `Reply` - Comment/reply entity
  - Many-to-One relationship with Board
  - Indexed for performance (idx_reply_board_bno)
  - Lazy loading implementation

**Repository Layer**
- `BoardRepository` - Spring Data JPA repository
- `ReplyRepository` - Reply data access
- `BoardSearch` - Custom search interface
- `BoardSearchImpl` - QueryDSL implementation
  - Dynamic search with multiple criteria (title, content, writer)
  - Complex join operations with reply count
  - Pagination support
  - DTO projection for optimized queries

**Service Layer**
- `BoardService` / `BoardServiceImpl` - Board business logic
  - CRUD operations
  - Image handling integration
  - Search functionality
  - Reply count aggregation
- `ReplyService` / `ReplyServiceImpl` - Reply management
  - Comment CRUD operations
  - Board association handling

**Controller Layer**
- `BoardController` - Web MVC board operations
  - List with pagination and search
  - Register, read, modify, remove operations
  - Validation and error handling
  - Redirect attribute management
- `ReplyController` - REST API for replies
  - RESTful endpoints for reply operations
- `UpDownController` - File upload/download handling
  - Multipart file processing
  - Thumbnail generation
- `SampleController` - Sample endpoints for testing

**DTO Layer**
- `BoardDTO` - Board data transfer object
- `BoardImageDTO` - Image metadata transfer
- `BoardListAllDTO` - Board list with images and reply count
- `BoardListReplyCountDTO` - Board list with reply count only
- `PageRequestDTO` - Pagination request parameters
- `PageResponseDTO` - Paginated response wrapper
- `ReplyDTO` - Reply data transfer
- `UploadFileDTO` / `UploadResultDTO` - File upload handling

**Configuration**
- `RootConfig` - Root application configuration
- `CustomServletConfig` - Servlet-specific configuration
- `SwaggerConfig` - API documentation setup
  - OAS 3.0 specification
  - Controller scanning
  - Custom API information

**Exception Handling**
- `CustomRestAdvice` - Global REST exception handler
  - Centralized error response management

#### Database Configuration
- **Connection**: MariaDB on localhost:3306
- **Database**: webdb
- **User**: webuser/webuser
- **DDL Strategy**: Update (spring.jpa.hibernate.ddl-auto=update)
- **SQL Logging**: Enabled with formatted output

#### File Upload Configuration
- **Upload Location**: C:\upload
- **Max File Size**: 10MB
- **Max Request Size**: 30MB
- **Multipart Support**: Enabled

#### Frontend
- **Templates**: Thymeleaf-based HTML templates
  - Layout system (layout1.html, basic.html)
  - Board pages (list, register, read, modify)
  - Example pages (ex1, ex2, hello)
- **Static Resources**:
  - Bootstrap-based styles (styles.css)
  - JavaScript modules:
    - reply.js - Reply management client-side logic
    - upload.js - File upload handling
    - scripts.js - General utilities
  - Favicon and assets

#### Test Coverage
Comprehensive test suites for all layers:
- `B01ApplicationTests` - Application context loading
- `DataSourceTests` - Database connection verification
- `BoardRepositoryTests` - Repository layer testing
- `ReplyRepositoryTests` - Reply repository testing
- `BoardServiceTests` - Service layer testing
- `ReplyServiceTests` - Reply service testing

#### Key Features Implemented

1. **Board Management**
   - Full CRUD operations
   - Multi-file image upload with thumbnails
   - Image association and management
   - Batch image deletion

2. **Search Functionality**
   - Dynamic search by title, content, writer
   - Multiple search criteria combination
   - Pagination support
   - QueryDSL-based type-safe queries

3. **Reply System**
   - Nested reply support
   - Reply count aggregation
   - RESTful API endpoints
   - Lazy loading for performance

4. **File Management**
   - UUID-based file naming
   - Thumbnail generation
   - File upload/download
   - Multiple file attachment per board

5. **Performance Optimization**
   - Batch fetching (@BatchSize)
   - Lazy loading strategies
   - Query optimization with QueryDSL
   - Index creation for foreign keys

6. **API Documentation**
   - Swagger UI integration
   - OAS 3.0 specification
   - Auto-generated API documentation

#### Server Configuration
- **Port**: 80 (HTTP)
- **Logging Levels**:
  - Spring Framework: INFO
  - Application (org.zerock): DEBUG

## Development Notes

### Design Decisions
- Used HashSet for image collection to prevent duplicates and allow null values
- Implemented orphanRemoval for automatic cleanup of detached images
- Applied @BatchSize(20) to optimize N+1 query problems
- Used Tuple for flexible DTO construction in complex queries
- Implemented bidirectional relationships with careful cascade management

### Best Practices Applied
- ToString exclusion for circular references (@ToString(exclude = "board"))
- Lazy loading for associated entities to prevent eager loading issues
- DTO projection for optimized read operations
- Validation with @Valid and BindingResult
- Flash attributes for one-time data transfer

### Known Considerations
- Upload path configured for Windows (C:\upload) - needs environment-specific configuration
- Server runs on port 80 - requires admin privileges on some systems
- DDL auto-update enabled - should be changed to validate in production

## Next Steps / TODO
- [ ] Implement security/authentication layer
- [ ] Add member management functionality
- [ ] Configure multi-profile setup (dev, prod)
- [ ] Add pagination for reply lists
- [ ] Implement file size validation on frontend
- [ ] Add image preview functionality
- [ ] Configure environment-specific upload paths
- [ ] Add comprehensive exception handling
- [ ] Implement audit logging
- [ ] Add performance monitoring

---

*Last Updated: 2024-11-21*  
*Commit: 7368c4a - 241121 commit*
