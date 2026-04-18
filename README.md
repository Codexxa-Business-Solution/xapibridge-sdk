# XAPIBridge SDK — SCORM/xAPI/LTI Integration Hub for Training Simulators

<div align="center">
  <p align="center">
    <img src="https://img.shields.io/badge/Python-3.10+-blue" alt="Python">
    <img src="https://img.shields.io/badge/SCORM-2004-green" alt="SCORM">
    <img src="https://img.shields.io/badge/xAPI-Tin%20Can-orange" alt="xAPI">
    <img src="https://img.shields.io/badge/LTI-1.3-blue" alt="LTI">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  </p>
  <p align="center">
    <h3>SCORM/xAPI/LTI Integration Hub for Corporate Training Simulators</h3>
    <p>Built by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a> — India's Premier Simulator Development Company</p>
    <p>Python • SCORM • xAPI • LTI 1.3 • LMS Integration • Moodle • SAP • Cornerstone</p>
  </p>
</div>

---

## 🚀 Overview

**XAPIBridge SDK** is a comprehensive integration hub that connects training simulators with enterprise Learning Management Systems (LMS). It supports SCORM 2004, xAPI (Experience API/Tin Can), and LTI 1.3 standards, enabling seamless data exchange between any simulator platform and corporate LMS environments like Moodle, SAP SuccessFactors, and Cornerstone OnDemand.

Built specifically for India's corporate training market, XAPIBridge handles the complexity of multi-standard LMS integration so simulator developers can focus on creating great training content.

### Why XAPIBridge SDK?

- **Multi-Standard Support** — SCORM 2004, xAPI, and LTI 1.3 in one SDK
- **Multi-LMS Compatibility** — Moodle, SAP SuccessFactors, Cornerstone, custom LMS
- **Real-Time Data Streaming** — Live session data to LMS dashboards
- **SCORM Package Builder** — Create SCORM packages programmatically
- **xAPI Statement Generator** — Generate xAPI statements from any event
- **LTI Launch Support** — Deep-link into simulators from LMS
- **Analytics Export** — CSV, PDF, API export for HR analytics
- **Compliance Reporting** — AICC, SCORM, xAPI audit trails

---

## 🎯 Key Features

### 1. SCORM 2004 Package Builder

```python
from xapibridge import SCORMBuilder, SCORMPackage, ActivityTree

# Create SCORM 2004 4th Edition package
builder = SCORMBuilder(
    version='2004-4th-edition',
    export_format='zip'
)

# Define learning activity
package = SCORMPackage(
    metadata={
        'title': 'Industrial Safety Training - Electrical Safety',
        'identifier': 'IND-SAFETY-001',
        'version': '1.0.0',
        'author': 'Codexxa Business Solutions',
        'description': 'Comprehensive electrical safety training for manufacturing workers',
        'language': 'en',
        'keywords': ['safety', 'electrical', 'OSHA', 'LOTO', 'manufacturing']
    },
    organization='AutoParts Manufacturing Ltd',
    mastery_score=80,
    time_limit=3600,
    max_attempts=3,
    passing_score=80
)

# Build activity tree
activity_tree = ActivityTree(
    root_id='safety-training-root',
    root_title='Electrical Safety Training'
)

# Add sequenced activities
activity_tree.add_activity(
    id='module-1',
    title='Introduction to Electrical Hazards',
    type='activity',
    data_from_lms={'mastery_score': 0},
    children=[
        {
            'id': 'lesson-1-1',
            'title': 'Understanding Electrical Risks',
            'type': 'content',
            'resource': 'lesson_1_1.html',
            'completion_threshold': 0.9
        },
        {
            'id': 'quiz-1-1',
            'title': 'Hazard Identification Quiz',
            'type': 'assessment',
            'questions': 10,
            'passing_score': 80
        }
    ]
)

activity_tree.add_activity(
    id='module-2',
    title='Lockout/Tagout Procedures',
    type='activity',
    prerequisites=['module-1'],
    children=[
        {
            'id': 'simulation-2-1',
            'title': 'LOTO Simulation',
            'type': 'simulation',
            'resource': 'loto_simulation.html',
            'mastery_score': 85,
            'interaction_type': 'sequencing'
        }
    ]
)

activity_tree.add_activity(
    id='module-3',
    title='Emergency Response',
    type='activity',
    children=[
        {
            'id': 'emergency-scenario',
            'title': 'Electrical Fire Response',
            'type': 'simulation',
            'resource': 'emergency_response.html',
            'time_limit': 600
        }
    ]
)

# Add sequencing rules
activity_tree.add_sequencing_rule(
    activity_id='module-2',
    rule_type='sequencing',
    condition='previous_attempt_completed',
    action='skip'
)

# Build SCORM package
scorm_package = builder.build(
    package=package,
    activities=activity_tree,
    resources=[
        {'id': 'lesson_1_1.html', 'path': './content/'},
        {'id': 'loto_simulation.html', 'path': './simulator/'},
        {'id': 'emergency_response.html', 'path': './simulator/'},
        {'id': 'lms.js', 'path': './scripts/'}
    ],
    imsmanifest_path='./imsmanifest.xml'
)

# Export package
output_path = scorm_package.export('./output/electrical_safety_trainer.zip')
print(f"SCORM package created: {output_path}")
print(f"Package size: {scorm_package.size_mb} MB")
```

### 2. xAPI Statement Generator

```python
from xapibridge import xAPIStatementGenerator, Actor, Verb, Object, Result

# Create xAPI LRS client
lrs = xAPIStatementGenerator(
    endpoint='https://lms.autoparts.com/data/xAPI/',
    auth={
        'method': 'oauth2',
        'client_id': 'xapibridge-client',
        'client_secret': os.environ.get('XAPI_SECRET'),
        'auth_endpoint': 'https://lms.autoparts.com/oauth/token'
    },
    version='1.0.3'
)

# Generate xAPI statement from simulator event
def log_simulator_event(event_type, session_data):
    actor = Actor(
        mbox='mailto:trainee001@autoparts.com',
        name='Ramesh Kumar',
        objectType='Agent'
    )
    
    verb_map = {
        'initialized': ('http://adlnet.gov/expapi/verbs/initialized', 'initialized'),
        'interacted': ('http://adlnet.gov/expapi/verbs/interacted', 'interacted'),
        'completed': ('http://adlnet.gov/expapi/verbs/completed', 'completed'),
        'passed': ('http://adlnet.gov/expapi/verbs/passed', 'passed'),
        'failed': ('http://adlnet.gov/expapi/verbs/failed', 'failed'),
        'scored': ('http://adlnet.gov/expapi/verbs/scored', 'scored')
    }
    
    if event_type not in verb_map:
        return None
    
    verb_uri, verb_display = verb_map[event_type]
    
    verb = Verb(
        id=verb_uri,
        display={'en-US': verb_display}
    )
    
    obj = Object(
        id='https://simulator.codexxa.in/activities/electrical-safety',
        definition={
            'name': {'en-US': 'Electrical Safety Training Simulator'},
            'description': {'en-US': 'Interactive LOTO and electrical safety simulation'},
            'type': 'http://adlnet.gov/expapi/activities/simulation'
        }
    )
    
    result = Result(
        score={'scaled': session_data['score'] / 100},
        success=session_data['passed'],
        completion=True,
        duration=f"PT{session_data['duration']}S",
        extensions={
            'https://xapi.codexxa.com/extensions/decision_points': session_data['decisions'],
            'https://xapi.codexxa.com/extensions/hints_used': session_data['hints'],
            'https://xapi.codexxa.com/extensions/critical_errors': session_data['errors']
        }
    )
    
    context = {
        'registration': session_data['registration_id'],
        'contextActivities': {
            'category': [{
                'id': 'http://xapi.edvoca.org/categories/simulator'
            }]
        },
        'extensions': {
            'https://xapi.codexxa.com/extensions/session_id': session_data['session_id'],
            'https://xapi.codexxa.com/extensions/scenario_id': session_data['scenario_id']
        }
    }
    
    statement = lrs.create_statement(
        actor=actor,
        verb=verb,
        obj=obj,
        result=result,
        context=context,
        timestamp=datetime.utcnow().isoformat() + 'Z'
    )
    
    return lrs.send(statement)

# Log various simulator events
events = [
    {
        'type': 'initialized',
        'data': {
            'session_id': 'sess-12345',
            'registration_id': 'reg-67890',
            'scenario_id': 'electrical-safety-001'
        }
    },
    {
        'type': 'interacted',
        'data': {
            'decisions': 5,
            'score': 75,
            'hints': 2,
            'errors': 1
        }
    },
    {
        'type': 'completed',
        'data': {
            'passed': True,
            'score': 88,
            'duration': 1820  # 30 minutes 20 seconds
        }
    }
]

for event in events:
    statement = log_simulator_event(event['type'], event['data'])
    print(f"Sent xAPI statement: {statement['id']}")
```

### 3. LTI 1.3 Integration

```python
from xapibridge import LTI13Launcher, LTIPlatform, DeepLinkBuilder

# Configure LTI 1.3 platform
lti = LTI13Launcher(
    platform='moodle',  # 'moodle' | 'canvas' | 'blackboard' | 'sapsf' | 'cornerstone'
    platform_url='https://lms.autoparts.com',
    client_id='xapibridge-lti-client',
    deployment_id=1,
    private_key=os.environ.get('LTI_PRIVATE_KEY'),
    public_key=os.environ.get('LTI_PUBLIC_KEY'),
    # OAuth2 endpoints from platform JWKS
    auth_endpoint='https://lms.autoparts.com/mod/lti/auth',
    token_endpoint='https://lms.autoparts.com/mod/lti/token',
    jwks_endpoint='https://lms.autoparts.com/mod/lti/jwks'
)

# Handle LTI launch request
async def handle_lti_launch(request):
    # Validate JWT token
    token = lti.validate_launch(request.id_token)
    
    # Extract user info
    user = {
        'sub': token.claim('sub'),
        'name': token.claim('name'),
        'email': token.claim('email'),
        'roles': token.claim('https://purl.imsglobal.org/spec/lti/claim/roles'),
        'platform': token.claim('https://purl.imsglobal.org/spec/lti/claim/tool_platform')
    }
    
    # Check if user has appropriate role
    allowed_roles = ['Instructor', 'Student', 'TeachingAssistant']
    if not any(role in user['roles'] for role in allowed_roles):
        raise LTIException('Insufficient permissions')
    
    # Create session
    session = await create_simulator_session(
        user_id=user['sub'],
        context_id=token.claim('https://purl.imsglobal.org/spec/lti/claim/context').get('id'),
        resource_id=token.claim('https://purl.imsglobal.org/spec/lti/claim/resource-link').get('id')
    )
    
    # Send grade passback when complete
    await lti.send_grade_passback(
        user_id=user['sub'],
        grade=session.score,
        comment='Training simulator completion score'
    )
    
    return session

# Deep linking for content selection
deep_link = DeepLinkBuilder(
    tool_url='https://simulator.codexxa.in/lti/deep-link',
    return_url='https://lms.autoparts.com/mod/lti/return'
)

# Create content item options for simulator selection
content_items = deep_link.create_items([
    {
        'type': 'lti.link',
        'title': 'Electrical Safety Training',
        'description': 'Interactive simulator for LOTO procedures and electrical safety',
        'url': 'https://simulator.codexxa.in/activities/electrical-safety',
        'icon': 'https://simulator.codexxa.in/icons/electrical-safety.png',
        'window': {'width': 1024, 'height': 768}
    },
    {
        'type': 'lti.link',
        'title': 'Fire Safety Simulation',
        'description': 'Emergency response training for fire situations',
        'url': 'https://simulator.codexxa.in/activities/fire-safety'
    },
    {
        'type': 'html',
        'title': 'Safety Guidelines Reference',
        'description': 'Quick reference guide for safety procedures',
        'html': '<iframe src="https://simulator.codexxa.in/reference/safety-guide"></iframe>',
        'target': 'embed'
    }
])

response = deep_link.create_response(content_items)
print(f"Deep link response: {response}")
```

---

## 🔗 Multi-LMS Support

### Moodle Integration

```python
from xapibridge.integrations import MoodleLMS

moodle = MoodleLMS(
    site_url='https://lms.autoparts.com',
    token=os.environ.get('MOODLE_TOKEN'),
    format='SCORM2004'
)

# Get course information
courses = await moodle.get_courses()
print(f"Available courses: {len(courses)}")

# Find target course
target_course = next(c for c in courses if c['shortname'] == 'SAFETY-101')
print(f"Target course: {target_course['fullname']}")

# Upload SCORM package
upload_result = await moodle.upload_scorm_package(
    course_id=target_course['id'],
    package_path='./output/electrical_safety_trainer.zip',
    name='Electrical Safety Training Simulator',
    intro='Interactive simulation for electrical safety and LOTO procedures'
)

print(f"Activity created: {upload_result['cmid']}")
print(f"SCORM module ID: {upload_result['module_id']}")

# Get completion data
completion_data = await moodle.get_scorm_completion(
    course_id=target_course['id'],
    scorm_id=upload_result['module_id'],
    users='all',
    date_from='2024-01-01'
)

print(f"Total completions: {len(completion_data)}")
print(f"Completion rate: {completion_data['completion_rate']}%")
```

### SAP SuccessFactors Integration

```python
from xapibridge.integrations import SAPSFIntegration

sapsf = SAPSFIntegration(
    subdomain='autoparts-sf',
    client_id=os.environ.get('SF_CLIENT_ID'),
    client_secret=os.environ.get('SF_CLIENT_SECRET'),
    company_id='autoparts'
)

# Connect to SAP SF Learning
learning = sapsf.connect_to_learning()

# Get assigned training
assignments = await learning.get_training_assignments(
    user_id='EMP-12345',
    status='assigned'
)

print(f"Assigned trainings: {len(assignments)}")

# Get external content definition
ext_content = await learning.create_external_content({
    'title': 'Electrical Safety Simulator',
    'description': 'Codexxa industrial safety training simulator',
    'url': 'https://simulator.codexxa.in/launch/sapsf',
    'type': 'EXTERNAL',
    'provider_type': 'LTI',
    'visibility': 'global',
    'thumbnail': 'https://simulator.codexxa.in/thumbnails/electrical.png'
})

print(f"External content ID: {ext_content['id']}")

# Assign to users
await learning.assign_training(
    content_id=ext_content['id'],
    user_ids=['EMP-12345', 'EMP-12346'],
    due_date='2024-03-31'
)

# Sync completion status
completion_sync = await learning.sync_completion(
    content_id=ext_content['id'],
    completions=[
        {'user_id': 'EMP-12345', 'status': 'completed', 'score': 88},
        {'user_id': 'EMP-12346', 'status': 'completed', 'score': 92}
    ]
)

print(f"Sync status: {completion_sync['status']}")
```

### Cornerstone OnDemand Integration

```python
from xapibridge.integrations import CornerstoneLMS

csod = CornerstoneLMS(
    base_url='https://autoparts.csod.com',
    client_id=os.environ.get('CSOD_CLIENT_ID'),
    client_secret=os.environ.get('CSOD_SECRET')
)

# Create content item for Cornerstone
content = await csod.create_content_item({
    'title': 'Industrial Safety Training Simulator',
    'description': 'AI-powered safety training with realistic scenarios',
    'contentType': 'SCORM',
    'url': 'https://simulator.codexxa.in/launch/cornerstone',
    'owner': 'Training Department',
    'translations': [
        {'locale': 'en-US', 'title': 'Industrial Safety Training Simulator'},
        {'locale': 'hi-IN', 'title': 'औद्योगिक सुरक्षा प्रशिक्षण सिम्युलेटर'}
    ],
    'metadata': {
        'language': ['en', 'hi'],
        'category': ['Safety', 'Compliance', 'Manufacturing'],
        'duration': 'PT45M'
    }
})

# Link to learning plan
await csod.add_to_learning_plan(
    content_id=content['id'],
    plan_id='safety-compliance-2024',
    user_ids='department:manufacturing'
)
```

---

## 📊 Analytics & Reporting

### Learning Record Store (LRS) Analytics

```python
from xapibridge.analytics import LearningAnalytics, ReportGenerator

analytics = LearningAnalytics(
    lrs_endpoint='https://lms.autoparts.com/data/xAPI/',
    auth={
        'method': 'basic',
        'username': os.environ.get('LRS_USER'),
        'password': os.environ.get('LRS_PASS')
    }
)

# Get learning activity statistics
stats = analytics.get_activity_stats(
    activity_id='https://simulator.codexxa.in/activities/electrical-safety',
    date_range={
        'from': '2024-01-01',
        'to': '2024-03-31'
    },
    group_by='user'
)

print("=== Electrical Safety Training Analytics ===")
print(f"Total Completions: {stats['total_completions']}")
print(f"Completion Rate: {stats['completion_rate']}%")
print(f"Average Score: {stats['avg_score']}%")
print(f"Average Duration: {stats['avg_duration']} minutes")
print(f"First Attempt Pass Rate: {stats['first_attempt_pass_rate']}%")

# Get learning path progress
path_progress = analytics.get_learning_path_progress(
    path_id='safety-certification-level-1',
    users='department:manufacturing'
)

for stage in path_progress:
    print(f"\n{stage['name']}:")
    print(f"  Completion: {stage['completion_rate']}%")
    print(f"  Avg Score: {stage['avg_score']}%")
    print(f"  On Track: {stage['on_track_count']}")
    print(f"  At Risk: {stage['at_risk_count']}")
```

### Report Generation

```python
from xapibridge.analytics import ReportGenerator, ComplianceReport

# Generate comprehensive report
report = ReportGenerator(
    organization='AutoParts Manufacturing Ltd',
    report_type='comprehensive',
    format='pdf'  # 'pdf' | 'excel' | 'csv'
)

# Create training completion report
completion_report = await report.generate(
    report_type='training_completion',
    parameters={
        'date_range': {'start': '2024-01-01', 'end': '2024-03-31'},
        'departments': ['Manufacturing', 'Quality', 'Maintenance'],
        'include_completion': True,
        'include_scores': True,
        'include_duration': True,
        'include_trend': True,
        'group_by': 'department'
    },
    template='corporate_compliance'
)

print(f"Report generated: {completion_report['file_path']}")
print(f"Total pages: {completion_report['pages']}")

# Generate compliance report
compliance = ComplianceReport(
    standards=['OSHA', 'Factory Act 1948', 'ISO-45001'],
    date_range='quarterly'
)

compliance_report = await compliance.generate(
    include_metrics=[
        'completion_rate',
        'assessment_scores',
        'time_to_competency',
        'certification_status'
    ],
    include_gaps=True,
    include_recommendations=True
)

print(f"Compliance report: {compliance_report}")
```

---

## 🔧 Simulator Integration

### Universal Adapter

```python
from xapibridge.adapters import SimulatorAdapter, EventMapper

# Create adapter for any simulator platform
adapter = SimulatorAdapter(
    simulator_type='generic',
    event_format='json',
    platform='unity'  # 'unity' | 'unreal' | 'webgl' | 'custom'
)

# Map simulator events to xAPI
event_mapper = EventMapper(
    mappings=[
        {
            'simulator_event': 'scenario.started',
            'xapi_verb': 'initialized',
            'xapi_object_type': 'activity'
        },
        {
            'simulator_event': 'decision.made',
            'xapi_verb': 'interacted',
            'xapi_object_type': 'interaction',
            'extract_score': lambda e: e['points_earned'] / e['points_possible'] * 100
        },
        {
            'simulator_event': 'scenario.completed',
            'xapi_verb': 'completed',
            'xapi_object_type': 'activity'
        },
        {
            'simulator_event': 'assessment.passed',
            'xapi_verb': 'passed',
            'xapi_object_type': 'assessment'
        },
        {
            'simulator_event': 'assessment.failed',
            'xapi_verb': 'failed',
            'xapi_object_type': 'assessment'
        }
    ]
)

# Middleware for simulator data capture
middleware = adapter.create_middleware()

# Express/Flask example
@app.post('/simulator/events')
async def capture_event(request):
    event_data = await request.json()
    
    # Map to xAPI
    xapi_statement = event_mapper.map(
        simulator_event=event_data['type'],
        data=event_data,
        actor=event_data['user_id'],
        activity_id=event_data['scenario_id']
    )
    
    # Send to LRS
    await lrs.send(xapi_statement)
    
    # Return acknowledgment
    return {'status': 'captured', 'statement_id': xapi_statement['id']}

# Start data streaming to LMS
await adapter.start_streaming(
    endpoint='/simulator/events/stream',
    batch_size=10,
    interval=5  # seconds
)
```

---

## 🛠️ Quick Start

### Installation

```bash
pip install xapibridge-sdk

# With SAP SuccessFactors support
pip install xapibridge-sdk[sapsf]

# All integrations
pip install xapibridge-sdk[all]
```

### Basic Usage

```python
from xapibridge import SCORMBuilder, xAPIStatementGenerator

# Create SCORM package
builder = SCORMBuilder()
package = builder.create_package(
    title='My Training Simulator',
    activities=[...],
    mastery_score=80
)
builder.export(package, './output.zip')

# Send xAPI statement
lrs = xAPIStatementGenerator(endpoint='https://lms.example.com/xAPI/')
lrs.send_statement({
    'actor': {'name': 'Test User', 'mbox': 'mailto:test@example.com'},
    'verb': {'id': 'http://adlnet.gov/expapi/verbs/completed'},
    'object': {'id': 'https://simulator.example.com/activity-1'}
})
```

---

## 📋 SDK API Reference

### Core Classes

| Class | Description |
|-------|-------------|
| `SCORMBuilder` | SCORM 2004 package creation |
| `SCORMPackage` | SCORM manifest and content definition |
| `ActivityTree` | Learning activity sequencing |
| `xAPIStatementGenerator` | xAPI statement creation and LRS communication |
| `LTI13Launcher` | LTI 1.3 deep linking and launch |
| `MoodleLMS` | Moodle LMS integration |
| `SAPSFIntegration` | SAP SuccessFactors integration |
| `CornerstoneLMS` | Cornerstone OnDemand integration |
| `LearningAnalytics` | xAPI data analytics |
| `SimulatorAdapter` | Universal simulator event adapter |

---

## 📚 Related SDKs from Codexxa

| SDK | Description |
|-----|-------------|
| **[SimAuth SDK](https://github.com/Codexxa-Business-Solution/simauth-sdk)** | AI-powered scenario authoring |
| **[MedSim AI SDK](https://github.com/Codexxa-Business-Solution/medsim-ai-sdk)** | AI patient medical training |
| **[Physicore SDK](https://github.com/Codexxa-Business-Solution/physicore-sdk)** | Real-time physics simulation |
| **[TrainNet SDK](https://github.com/Codexxa-Business-Solution/trainnet-sdk)** | Multi-user collaborative training |
| **[IndusSim SDK](https://github.com/Codexxa-Business-Solution/indussim-sdk)** | Industrial training simulator |

---

## 💼 Enterprise Solutions

Codexxa Business Solutions Pvt Ltd specializes in:

- **LMS Integration** — SCORM, xAPI, LTI for corporate learning platforms
- **Simulator Development** — Unity, Unreal, WebGL training simulators
- **Analytics Platforms** — Learning analytics and compliance reporting
- **Corporate Training** — Enterprise learning management integration

### Contact Us

- **Website:** [codexxa.in](https://codexxa.in)
- **Simulator Solutions:** [codexxa.in/simulator-development](https://codexxa.in)
- **Contact:** [codexxa.in/contact](https://codexxa.in)

---

## 📄 License

MIT License - Copyright © 2024 [Codexxa Business Solutions Pvt Ltd](https://codexxa.in)

<div align="center">
  <strong>Built with ❤️ by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a></strong>
</div>