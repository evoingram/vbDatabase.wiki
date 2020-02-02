I am working on an online version of my access database, and these are some notes about how it will be set up.

# Ported Prototype
* Marketing Website with login 

## Customer Facing
* Need one full process for each jurisdiction  
* Login to dashboard (see wire frame)
* Organized by case 
* Case info on the left side, buttons to add case on left 
* Top menu to do new transcript order within a case (see wire frame)
* specific date info at top of transcript (see wire frame)
* Order history below (see wire frame)
* Status sidebar (info/audio/payment)  (stage 1-4) 

## Transcript Production
### Stage 1
* **(customer) Put case info in/import from case manager**
* **(customer) Put order info in**
* **(customer) upload audio if necessary**
* (company) order audio if necessary 
* **(customer) pay deposit**
* (company) auto-bill if previously approved 
* (company) send order confirmation 
* (company) update transcript status 
* (company) Have AQC send customer notification (push, email, cortana, text)
### Stage 2
* (company) put on availability calendar/schedule tasks 
* (company) send out to various Wunderlist lists transcriber 
* (company) possibly send out to transcriber 
* (company) Have AQC send transcriber notification (push, email, cortana, text)
* (company) generate documents 
* (company) transcribe or have transcribed 
* (company) receive from transcriber 
* (company) process from transcriber 
* (company) update transcript status 
* (company) Have AQC send customer notification (push, email, cortana, text)
### Stage 3
* (company) audio proof (possibly send to proofer) 
* (company) send out to various Wunderlist lists proofer 
* (company) Have AQC send proofer notification (push, email, cortana, text)
* (company) receive from proofer 
* (company) update transcript status 
* (company) Have AQC send customer notification (push, email, cortana, text)
### Stage 4
* **(customer) update w/ spellings if possible/necessary**
* (company) finalize transcript 
* (company) make various versions of transcript 
* (company) create transcript zip 
* (company) upload transcript ZIP/documents
* (company) send to customer 
* (company) issue refund or bill as necessary 
* **(customer) pay/receive balance as necessary**
* (company) update transcript status
* (company) Have AQC send customer notification (push, email, cortana, text)

## OAPI Connectivity Needs
* Keep templates on OAPI 
* Have AQC tell OAPI to generate documents and save on AQC 
* might have to save a copy on sharepoint and copy the copy 
     * Include onenote summary 
* Have AQC generate autocorrect, spellings/info document  
     * Can't do autocorrect remotely, will have to hook up some other way 
* Have AQC send job to transcriber 
* Have AQC send transcriber notification (push, email, cortana, text)
* Have transcriber upload to AQC 
* Have AQC tell OAPI to process the document, and save on AQC 
* Have AQC send proofer notification (push, email, cortana, text)
* Have AQC send job to proofer  
* Have proofer audio-proof in OAPI 
* Have AQC tell OAPI to process document, and save on AQC 
* Have AQC interact with customer about spellings/details 
* Have AQC tell OAPI to finalize transcript, save all versions, and save on AQC 
* Have AQC send customer notifications (push, email, cortana, text)
## Other Things Needed
* AQC should be able to add proofer, transcriber, project manager users 
* AQC users should have access to certain documents and commands
* AQC should be able to send invoice reminders to customers 
* AQC should be able to track expenses 
* AQC should be able to generate company sales, expenses, job status, assignment, taxes reports 
* AQC should be able to pay/track contractor pay 
* AQC should be able to plug into various case mgmt APIs 
* AQC mobile app version should be able to record audio 
* Need manager of each project for whom notifications will go to 


## Site Skeleton/Components:

### Customer:
 
* Login
* Register
* Profile
* Dashboard
     * enter case info
     * enter per-date info
     * import from case mgmt system
     * record audio
     * view related docs
     * available document list
     * Transcript Status 
     * Order Status
     * Info Review/Save Form
     * Case History/Previous Order List by Date
     * Upload Files
     * Download Transcript
     * Make Payment
     * Payment Status
     * Area for dealing with spellings
     * Notification History
     * download audio
     * link to player
     * Send Email Notification (automatic, not customer-initiated)
     * Ability to add due date to different calendar/to-do apps

### Project Manager
* Login
* Register
* Profile
* Dashboard
     * assign proofer/transcriber
     * add new proofer/transcriber
     * process jobs
     * view reports, schedules
          * sales by time period
          * current schedule/coverage
          * list of all jobs assigned
          * unassigned jobs
          * jobs by stage
          * sales by customer
          * view invoice/any job's info 
          * search jobs
          * search citations
          * edit citations
          * edit jobs
          * unpaid invoices
     * submit IT support tickets
     * Profile
     * download audio
     * link to player
     * Send Email Notification (mostly automatic)
     * Deliver transcript
     * Ability to add tasks to different to-do apps
     * submit admin tickets
     * send invoice reminders
     * roman numeral converter
     * commonly used references (judge names of a jurisdiction, measurements, whatever else)
     * pay transcribers/proofers

### Transcriber
* Login
* Register
* Profile
* Dashboard
     * Available Job List
     * View Currently Assigned Jobs
     * Profile
     * link to transcribe in office online
     * download autocorrect
     * ability to download/use generated autocorrect file
     * payment history
     * invoice
     * download audio
     * link to player
     * Send Email Notification (automatic, not transcriber-initiated)
     * Ability to add tasks to different to-do apps
     * roman numeral converter
     * commonly used references (judge names of a jurisdiction, measurements, whatever else)

### Proofer
* Login
* Register
* Profile
* Dashboard
     * link to player
     * link to document in office online
     * Profile
     * download audio
     * link to player
     * Send Email Notification (automatic, not proofer-initiated)
     * Ability to add tasks to different to-do apps
     * roman numeral converter
     * commonly used references (judge names of a jurisdiction, measurements, whatever else)

### Admin
* Login
* Register
* Profile
* Dashboard
     * Add users of any type
     * download audio
     * link to player
     * Send Email Notification
     * Ability to add tasks to different to-do apps
     * Assign projects to managers
     * be project manager/view as project manager
     * roman numeral converter
     * commonly used references (judge names of a jurisdiction, measurements, whatever else)
     * pay payroll/contractor bills

### Automation Components:
* create new pp invoice
* create new wunderlist tasks
* select wunderlist list
* create new wunderlist list
* email notification
* generate document
* edit current pp invoice
* cancel pp invoice
* issue refund
* import case from case mgmt api
* send push/cortana notification
* update/generate cortana cards
* get authority from courtlistener/internal database
* send balance due invoice
     * 