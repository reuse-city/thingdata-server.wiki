v1.0 - December 2024

# ThingData Protocol Specification
Version 1.0.0 (2024)

## 1. Introduction

### 1.1 Purpose and Goals

ThingData is an open protocol for documenting and sharing repair knowledge. Its primary aims are to:
- Extend the lifetime of goods and materials
- Make repair knowledge accessible and verifiable
- Support local adaptation of repair methods
- Track environmental and social impact of repairs
- Enable community-driven knowledge sharing

### 1.2 Core Principles

#### Open Knowledge
- All repair knowledge should be freely accessible
- Multiple perspectives should be preserved
- Local adaptations should be encouraged
- Community knowledge is valuable

#### Decentralization
- No single point of control
- Federation between instances
- Community governance
- Local autonomy

#### Sustainability
- Promote repair over replacement
- Track environmental impact
- Document resource efficiency
- Support circular economy

#### Inclusivity
- Multiple languages supported
- Various knowledge systems respected
- Different repair approaches validated
- Local contexts considered

### 1.3 Key Concepts

ThingData operates through four core entities that work together to create a comprehensive repair knowledge ecosystem:

#### Things
Physical objects and their variations across:
- Time (versions, generations)
- Space (geographical variants)
- Function (adaptations, modifications)
- Context (use cases, environments)

#### Stories
Real-world experiences of:
- Repairs
- Maintenance
- Modifications
- Transformations
- Adaptations
- Part replacements

#### Guides
Structured knowledge resources:
- Service documentation
- Component specifications
- Repair procedures
- Maintenance schedules
- Transformation tutorials
- Tool requirements
- Safety guidelines

#### Resources
External knowledge sources:
- Manufacturer manuals
- Video tutorials
- Technical specifications
- Documentation archives
- Community discussions
- Educational materials
- Repair databases

Each Resource includes:
- Original source location
- Internet Archive backup
- Content verification
- Access requirements
- Usage context
- Format details

The key distinction is that Resources represent external knowledge that ThingData tracks and preserves, while Things, Stories, and Guides are native ThingData entities. These four entity types work together to create a comprehensive system for documenting and sharing repair knowledge.

## 2. Data Models

### 2.1 Thing Model
```json
{
  "id": "UUID",
  "created_at": "datetime",
  "updated_at": "datetime",
  "data": {
    "name": {
      "default": "string",
      "translations": {"lang_code": "string"}
    },
    "manufacturer": {
      "name": "string",
      "website": {
        "primary": "string",
        "archive": {
          "wayback": "string?",
          "archived_date": "ISO8601?",
          "status": "enum(AVAILABLE|PENDING|FAILED)"
        }
      },
      "contact": "string?"
    },
    "model": {
      "name": "string",
      "number": "string?",
      "series": "string?",
      "year": "number?",
      "generation": "string?",
      "variations": [{
        "market": "string",
        "identifier": "string",
        "differences": ["string"]
      }]
    },
    "physical_properties": {
      "dimensions": {
        "length": {"value": "number", "unit": "string"},
        "width": {"value": "number", "unit": "string"},
        "height": {"value": "number", "unit": "string"}
      },
      "weight": {
        "value": "number",
        "unit": "string"
      },
      "materials": [{
        "name": "string",
        "type": "string",
        "recyclable": "boolean",
        "hazardous": "boolean"
      }]
    },
    "sustainability": {
      "repairability_score": "number?",
      "lifetime_expectancy": "string?",
      "energy_rating": "string?",
      "certifications": [{
        "name": "string",
        "issuer": "string",
        "date": "ISO8601"
      }]
    },
    "relationships": {
      "is_part_of": ["UUID"],
      "has_parts": ["UUID"],
      "works_with": ["UUID"],
      "replaced_by": ["UUID"],
      "compatible_with": ["UUID"]
    },
    "documentation": [{
      "type": "string",
      "title": "string",
      "url": {
        "primary": "string",
        "archive": {
          "wayback": "string?",
          "archived_date": "ISO8601?",
          "status": "enum(AVAILABLE|PENDING|FAILED)"
        }
      }
    }]
  }
}
```

### 2.2 Story Model
```json
{
  "id": "UUID",
  "thing_id": "UUID",
  "created_at": "datetime",
  "updated_at": "datetime",
  "data": {
    "type": ["repair"|"maintenance"|"modification"|"diagnosis"],
    "version": {
      "number": "string",
      "parent_uri": "URI?",
      "date": "ISO8601",
      "history": [{
        "version": "string",
        "date": "ISO8601",
        "changes": ["string"],
        "author_uri": "URI"
      }]
    },
    "author": {
      "uri": "URI",
      "name": "string",
      "instance_uri": "URI",
      "expertise": ["string"],
      "certifications": ["string"]
    },
    "metadata": {
      "title": {
        "default": "string",
        "translations": {"lang_code": "string"}
      },
      "description": {
        "default": "string",
        "translations": {"lang_code": "string"}
      },
      "difficulty": "enum(EASY|MEDIUM|HARD|EXPERT)",
      "time_estimate": {
        "duration": "number",
        "unit": "string",
        "skill_factor": "string?"
      },
      "cost_estimate": {
        "amount": "number",
        "currency": "string",
        "region": "string?",
        "date": "ISO8601"
      }
    },
    "prerequisites": {
      "skills": [{
        "name": "string",
        "level": "enum(BASIC|INTERMEDIATE|ADVANCED)",
        "description": "string"
      }],
      "tools": [{
        "thing_uri": "URI",
        "required": "boolean",
        "alternatives": ["URI"]
      }],
      "parts": [{
        "thing_uri": "URI",
        "quantity": "number",
        "required": "boolean",
        "alternatives": ["URI"]
      }],
      "safety": {
        "warnings": ["string"],
        "equipment": ["URI"],
        "certifications_needed": ["string"]
      }
    },
    "procedure": {
      "steps": [{
        "order": "number",
        "title": {
          "default": "string",
          "translations": {"lang_code": "string"}
        },
        "description": {
          "default": "string",
          "translations": {"lang_code": "string"}
        },
        "warnings": ["string"],
        "media": [{
          "uri": "URI",
          "type": "string",
          "caption": "string",
          "timestamp": "string?",
          "archive": {
            "wayback": "string?",
            "archived_date": "ISO8601?",
            "status": "enum(AVAILABLE|PENDING|FAILED)",
            "local_cache": "URI?"
          }
        }],
        "duration": {
          "estimate": "number",
          "unit": "string"
        },
        "tools_used": ["URI"],
        "parts_used": ["URI"],
        "verification": {
          "checks": ["string"],
          "success_indicators": ["string"]
        }
      }]
    },
    "outcomes": {
      "success_rate": "number?",
      "reported_results": [{
        "date": "ISO8601",
        "success": "boolean",
        "notes": "string",
        "reporter_uri": "URI"
      }],
      "limitations": ["string"],
      "improvements_needed": ["string"]
    },
    "environmental_impact": {
      "waste_prevented": {
        "amount": "number",
        "unit": "string"
      },
      "energy_saved": {
        "amount": "number",
        "unit": "string"
      },
      "co2_prevented": {
        "amount": "number",
        "unit": "string"
      },
      "materials_recovered": [{
        "material": "string",
        "amount": "number",
        "unit": "string"
      }]
    }
  }
}
```

### 2.3 Guide Model
```json
{
  "id": "UUID",
  "created_at": "datetime",
  "updated_at": "datetime",
  "data": {
    "type": {
      "primary": ["manual"|"tutorial"|"specification"|"documentation"],
      "secondary": ["repair"|"maintenance"|"transformation"|"safety"]
    },
    "title": {
      "default": "string",
      "translations": {"lang_code": "string"}
    },
    "source": {
      "type": ["manufacturer"|"community"|"professional"|"regulatory"],
      "url": {
        "primary": "string",
        "archive": {
          "wayback": "string?",
          "archived_date": "ISO8601?",
          "status": "enum(AVAILABLE|PENDING|FAILED)",
          "local_cache": "URI?"
        }
      },
      "platform": "string?",
      "author": "string?",
      "publication_date": "datetime?",
      "license": "string?"
    },
    "coverage": {
      "things": ["UUID"],
      "models": ["string"],
      "regions": ["string"],
      "periods": [{
        "start": "datetime",
        "end": "datetime?"
      }]
    },
    "content": {
      "summary": {
        "default": "string",
        "translations": {"lang_code": "string"}
      },
      "requirements": {
        "skills": ["string"],
        "tools": ["string"],
        "materials": ["string"],
        "certifications": ["string"]
      },
      "warnings": [{
        "default": "string",
        "translations": {"lang_code": "string"},
        "severity": "enum(INFO|CAUTION|WARNING|DANGER)"
      }]
    },
    "relationships": {
      "supports": ["UUID"],
      "requires": ["UUID"],
      "supersedes": ["UUID"],
      "complements": ["UUID"],
      "contradicts": ["UUID"]
    },
    "external_resources": [{
      "type": "string",
      "title": "string",
      "url": {
        "primary": "string",
        "archive": {
          "wayback": "string?",
          "archived_date": "ISO8601?",
          "status": "enum(AVAILABLE|PENDING|FAILED)",
          "local_cache": "URI?"
        }
      },
      "relevance": "string"
    }]
  }
}
```

### 2.4 Relationship Model

```json
{
  "id": "UUID",
  "created_at": "datetime",
  "updated_at": "datetime",
  "data": {
    "source": {
      "type": ["thing"|"story"|"guide"],
      "uri": "URI"
    },
    "target": {
      "type": ["thing"|"story"|"guide"],
      "uri": "URI"
    },
    "relationship_type": {
      "primary": ["component"|"accessory"|"alternative"|"prerequisite"|"reference"],
      "subtype": "string?"
    },
    "properties": {
      "required": "boolean",
      "quantity": "number?",
      "direction": ["unidirectional"|"bidirectional"],
      "strength": "enum(WEAK|MEDIUM|STRONG)",
      "temporal": {
        "valid_from": "ISO8601?",
        "valid_until": "ISO8601?"
      }
    },
    "metadata": {
      "description": {
        "default": "string",
        "translations": {"lang_code": "string"}
      },
      "notes": ["string"],
      "verified": "boolean",
      "verified_by": "URI?"
    },
    "constraints": {
      "geographical": ["string"],
      "technical": ["string"],
      "regulatory": ["string"]
    }
  }
}
```

### 2.5 Resource Model

```json
{
  "id": "UUID",
  "created_at": "datetime",
  "updated_at": "datetime",
  "data": {
    "type": ["document"|"image"|"video"|"3d_model"|"schematic"],
    "title": {
      "default": "string",
      "translations": {"lang_code": "string"}
    },
    "description": {
      "default": "string",
      "translations": {"lang_code": "string"}
    },
    "source": {
      "url": {
        "primary": "string",
        "archive": {
          "wayback": "string?",
          "archived_date": "ISO8601?",
          "status": "enum(AVAILABLE|PENDING|FAILED)",
          "local_cache": "URI?"
        }
      },
      "author": "string?",
      "publisher": "string?",
      "publication_date": "ISO8601?"
    },
    "metadata": {
      "format": "string",
      "size": "number",
      "language": "string?",
      "license": "string?",
      "version": "string?"
    },
    "validation": {
      "last_checked": "ISO8601",
      "status": "enum(ACTIVE|ARCHIVED|BROKEN)",
      "checksum": "string?",
      "verified": "boolean"
    },
    "usage": {
      "referenced_by": ["URI"],
      "context": ["string"],
      "accessibility": {
        "requires_registration": "boolean",
        "requires_payment": "boolean",
        "region_restricted": "boolean"
      }
    }
  }
}
```

### Example Relationships

1. Thing Component Relationship:
```json
{
  "source": {
    "type": "thing",
    "uri": "thing:appliance/washer-x100"
  },
  "target": {
    "type": "thing",
    "uri": "thing:component/motor-m200"
  },
  "relationship_type": {
    "primary": "component",
    "subtype": "essential"
  },
  "properties": {
    "required": true,
    "quantity": 1,
    "direction": "unidirectional",
    "strength": "STRONG"
  }
}
```

2. Guide Reference Relationship:
```json
{
  "source": {
    "type": "guide",
    "uri": "guide:repair/washer-bearing"
  },
  "target": {
    "type": "guide",
    "uri": "guide:safety/bearing-replacement"
  },
  "relationship_type": {
    "primary": "reference",
    "subtype": "prerequisite"
  },
  "properties": {
    "required": true,
    "direction": "unidirectional",
    "strength": "STRONG"
  }
}
```
// A Guide about replacing a washing machine bearing
{
  "id": "guide:repair/washer-bearing-replacement",
  "data": {
    "type": {
      "primary": "tutorial",
      "secondary": "repair"
    },
    "title": {
      "default": "Complete Washing Machine Bearing Replacement Guide",
      "translations": {"de": "Komplette Anleitung zum Austausch des Waschmaschinenlagers"}
    },
    "content": {
      "summary": {
        "default": "Step by step guide for replacing front-load washer bearings"
      },
      "requirements": {
        "skills": ["Basic mechanical", "Heavy lifting"],
        "tools": ["Bearing puller", "Socket set"],
        "materials": ["Replacement bearing kit"]
      }
    },
    "external_resources": [
      // Here the Guide references specific Resources
      {
        "resource_id": "resource:video/bearing-removal-technique",
        "relevance": "Shows detailed bearing removal process",
        "timestamp": "5:30"
      },
      {
        "resource_id": "resource:document/manufacturer-specifications",
        "relevance": "Original bearing specifications"
      }
    ]
  }
}

// The referenced Resources
{
  "id": "resource:video/bearing-removal-technique",
  "data": {
    "type": "video",
    "title": {
      "default": "Advanced Bearing Removal Techniques"
    },
    "source": {
      "url": {
        "primary": "https://youtube.com/watch?v=abc123",
        "archive": {
          "wayback": "https://web.archive.org/web/20240327/https://youtube.com/watch?v=abc123",
          "archived_date": "2024-03-27",
          "status": "AVAILABLE"
        }
      },
      "author": "RepairGuru",
      "platform": "YouTube"
    }
  }
}

## 3. Federation System

### 3.1 Instance Structure
```json
{
  "instance": {
    "id": "URI",
    "name": "string",
    "type": ["repair_cafe"|"manufacturer"|"community"|"research"|"regulatory"],
    "profile": {
      "description": "string",
      "location": {
        "city": "string",
        "country": "string",
        "coordinates": [number, number]
      },
      "specializations": ["string"],
      "languages": ["string"]
    },
    "technical": {
      "version": "string",
      "capabilities": ["string"],
      "endpoints": {
        "webfinger": "URL",
        "api": "URL",
        "federation": "URL"
      },
      "public_key": "string"
    }
  }
}
```

### 3.2 Federation Protocol
```json
{
  "federation": {
    "discovery": {
      "protocol": "webfinger",
      "lookup": "/.well-known/webfinger"
    },
    "sync": {
      "protocol": "activitypub",
      "activities": [
        "Create",
        "Update",
        "Delete",
        "Verify",
        "Dispute",
        "Resolve"
      ]
    },
    "validation": {
      "signatures": true,
      "consensus_required": ["safety", "regulatory"],
      "local_override": true
    }
  }
}
```

### 3.3 Content Synchronization
```json
{
  "sync_request": {
    "thing_id": "URI",
    "known_versions": ["URI"],
    "local_context": {
      "region": "string",
      "preferences": ["string"]
    }
  },
  "sync_response": {
    "relevant_versions": ["URI"],
    "conflicts": ["URI"],
    "resolution_suggestions": ["URI"]
  }
}
```

### 3.4 Resource Federation
```json
{
  "resource_federation": {
    "archive_policy": {
      "create_archive": true,
      "check_frequency": "7d",
      "local_cache": {
        "enabled": true,
        "max_size": "100MB",
        "formats": ["pdf", "html", "txt", "jpg", "png"]
      },
      "federation_sharing": {
        "share_cache": true,
        "max_share_size": "50MB"
      }
    },
    "content_validation": {
      "verify_checksums": true,
      "require_multiple_sources": true,
      "minimum_copies": 2
    }
  }
}
```

### 3.5 Trust Model
```json
{
  "trust": {
    "levels": {
      "verified": "Cryptographically signed content",
      "consensus": "Community-verified content",
      "reported": "Content with warnings",
      "untrusted": "New or disputed content"
    },
    "verification": {
      "methods": ["signature", "consensus", "authority"],
      "thresholds": {
        "consensus": {
          "minimum_verifications": 3,
          "timeframe": "72h"
        }
      }
    },
    "delegation": {
      "trust_chains": true,
      "max_depth": 3,
      "require_direct_verification": ["safety"]
    }
  }
}
```

## 4. Governance Model

### 4.1 Core Principles

#### Knowledge Democracy
- All forms of repair knowledge are valuable
- Multiple valid approaches can coexist
- Local expertise is respected
- Community consensus over central authority

#### Safety Priority
- Safety information supersedes other concerns
- Mandatory safety reviews for critical repairs
- Clear warning systems
- Rapid safety update propagation

#### Knowledge Diversity
- Support for multiple repair methods
- Cultural context preservation
- Resource availability consideration
- Skill level adaptation

#### Environmental Responsibility
- Promote longest possible product life
- Track environmental impact
- Document resource efficiency
- Support circular economy

### 4.2 Governance Structure
```json
{
  "governance": {
    "levels": {
      "local": {
        "scope": "instance",
        "autonomy": ["content", "moderation", "policies"],
        "responsibilities": [
          "content_creation",
          "local_verification",
          "community_management",
          "dispute_resolution"
        ]
      },
      "regional": {
        "scope": "geographic_cluster",
        "focus": [
          "regional_standards",
          "local_regulations",
          "resource_availability",
          "cultural_practices"
        ]
      },
      "federation": {
        "scope": "network",
        "responsibilities": [
          "protocol_development",
          "safety_standards",
          "interoperability",
          "conflict_resolution"
        ]
      }
    },
    "councils": {
      "technical": {
        "scope": "protocol_development",
        "election": "merit_based",
        "term": "1y"
      },
      "safety": {
        "scope": "safety_standards",
        "election": "expertise_based",
        "term": "2y"
      },
      "community": {
        "scope": "governance",
        "election": "community_vote",
        "term": "1y"
      }
    }
  }
}
```

### 4.3 Decision-Making Process

#### Local Decisions
```json
{
  "local_governance": {
    "content_decisions": {
      "verification": {
        "community_review": {
          "minimum_reviewers": 3,
          "consensus_threshold": 0.75,
          "review_period": "7d"
        },
        "expert_review": {
          "required_for": ["safety", "regulatory"],
          "credentials_check": true
        }
      },
      "moderation": {
        "grounds": ["safety", "accuracy", "spam", "copyright"],
        "appeal_process": true,
        "transparency_required": true
      }
    }
  }
}
```

#### Federation Decisions
```json
{
  "federation_governance": {
    "voting": {
      "weight_calculation": {
        "instance_age": "number",
        "contribution_quality": "number",
        "community_trust": "number"
      },
      "decision_types": {
        "protocol_changes": {
          "quorum": 0.75,
          "majority": 0.67,
          "review_period": "30d"
        },
        "safety_standards": {
          "quorum": 0.85,
          "majority": 0.75,
          "review_period": "14d"
        },
        "general_policies": {
          "quorum": 0.51,
          "majority": 0.60,
          "review_period": "14d"
        }
      }
    }
  }
}
```

### 4.4 Conflict Resolution
```json
{
  "conflict_resolution": {
    "process": {
      "levels": [
        "automated",
        "community",
        "council",
        "federation"
      ],
      "escalation_criteria": ["string"],
      "timeframes": {
        "initial_response": "24h",
        "community_review": "7d",
        "council_decision": "14d",
        "federation_resolution": "30d"
      }
    },
    "resolution_types": {
      "merge": "Combine valid approaches",
      "split": "Maintain as alternatives",
      "deprecate": "Mark as obsolete",
      "override": "Replace with new version"
    },
    "documentation": {
      "required_fields": [
        "rationale",
        "evidence",
        "impact_assessment",
        "community_feedback"
      ],
      "preservation": "All resolution steps must be documented"
    }
  }
}
```

## 5. Implementation Requirements

### 5.1 Core Technical Requirements

```json
{
  "technical_requirements": {
    "data_storage": {
      "persistence": {
        "database": "PostgreSQL 15+",
        "json_support": "JSONB required",
        "full_text_search": true
      },
      "backup": {
        "frequency": "daily",
        "retention": "90d",
        "encryption": true
      },
      "archival": {
        "external_content": true,
        "local_cache": true,
        "wayback_integration": true
      }
    },
    "api": {
      "rest": {
        "required": true,
        "openapi": "3.0+",
        "documentation": true
      },
      "federation": {
        "activitypub": true,
        "webfinger": true
      }
    },
    "security": {
      "authentication": true,
      "authorization": true,
      "encryption": {
        "in_transit": true,
        "at_rest": true
      }
    }
  }
}
```

### 5.2 API Endpoints

#### Core Endpoints
```text
# Thing Management
GET    /api/v1/things
POST   /api/v1/things
GET    /api/v1/things/{id}
PUT    /api/v1/things/{id}
DELETE /api/v1/things/{id}

# Story Management
POST   /api/v1/stories
GET    /api/v1/stories
GET    /api/v1/stories/{id}
PUT    /api/v1/stories/{id}
DELETE /api/v1/stories/{id}

# Guide Management
POST   /api/v1/guides
GET    /api/v1/guides
GET    /api/v1/guides/{id}
PUT    /api/v1/guides/{id}
DELETE /api/v1/guides/{id}

# Resource Management
POST   /api/v1/resources
GET    /api/v1/resources
GET    /api/v1/resources/{id}
PUT    /api/v1/resources/{id}
DELETE /api/v1/resources/{id}

# Relationship Management
POST   /api/v1/relationships
GET    /api/v1/relationships
GET    /api/v1/relationships/{id}
PUT    /api/v1/relationships/{id}
DELETE /api/v1/relationships/{id}
```

#### Federation Endpoints
```text
GET    /.well-known/webfinger
GET    /api/v1/federation/discover
POST   /api/v1/federation/sync
GET    /api/v1/federation/status
```

#### Governance Endpoints
```text
POST   /api/v1/verify
POST   /api/v1/dispute
GET    /api/v1/conflicts
POST   /api/v1/conflicts/{id}/resolve
```

### 5.3 Data Validation Requirements

```json
{
  "validation": {
    "input": {
      "schema_validation": true,
      "format_checking": true,
      "relationship_integrity": true
    },
    "content": {
      "uri_verification": true,
      "media_validation": true,
      "safety_review": {
        "required_for": ["repair_procedures", "modifications"],
        "review_type": "expert"
      }
    },
    "federation": {
      "signature_verification": true,
      "content_verification": true,
      "trust_chain_validation": true
    }
  }
}
```

### 5.4 Performance Requirements

```json
{
  "performance": {
    "response_times": {
      "read_operations": "< 200ms",
      "write_operations": "< 500ms",
      "search_operations": "< 1s"
    },
    "availability": {
      "uptime": "99.9%",
      "planned_maintenance": "scheduled",
      "offline_operation": "supported"
    },
    "scalability": {
      "concurrent_users": "1000+",
      "data_volume": "unlimited",
      "federation_connections": "unlimited"
    }
  }
}
```

### 5.5 Security Requirements

```json
{
  "security": {
    "authentication": {
      "methods": ["JWT", "OAuth2"],
      "session_management": true,
      "rate_limiting": true
    },
    "authorization": {
      "role_based": true,
      "permission_granularity": "endpoint",
      "federation_rules": true
    },
    "data_protection": {
      "encryption": {
        "in_transit": "TLS 1.3+",
        "at_rest": "AES-256"
      },
      "privacy": {
        "data_minimization": true,
        "user_consent": true,
        "right_to_delete": true
      }
    }
  }
}
```

### 5.6 Documentation Requirements

```json
{
  "documentation": {
    "api": {
      "openapi": true,
      "examples": true,
      "error_handling": true
    },
    "implementation": {
      "setup_guide": true,
      "configuration": true,
      "deployment": true
    },
    "governance": {
      "policies": true,
      "procedures": true,
      "guidelines": true
    }
  }
}
```
# ThingData Protocol - Implementation Examples

## Example Set 1: Washing Machine Repair

### Thing: Front-Loading Washing Machine
```json
{
  "id": "thing:appliance/bosch/waf28480/eu",
  "data": {
    "name": {
      "default": "Bosch WAF28480 Front Load Washing Machine",
      "translations": {
        "de": "Bosch WAF28480 Frontlader Waschmaschine"
      }
    },
    "manufacturer": {
      "name": "Bosch",
      "website": {
        "primary": "https://www.bosch-home.com/",
        "archive": {
          "wayback": "https://web.archive.org/web/20240327/https://www.bosch-home.com/",
          "archived_date": "2024-03-27"
        }
      }
    },
    "model": {
      "name": "WAF28480",
      "series": "Serie 6",
      "year": 2022,
      "variations": [{
        "market": "EU",
        "identifier": "WAF28480/EU",
        "differences": ["230V power system", "EU energy label"]
      }]
    },
    "physical_properties": {
      "dimensions": {
        "height": {"value": 84.8, "unit": "cm"},
        "width": {"value": 59.8, "unit": "cm"},
        "depth": {"value": 59.0, "unit": "cm"}
      },
      "weight": {
        "value": 72.8,
        "unit": "kg"
      },
      "materials": [{
        "component": "drum",
        "material": "stainless steel",
        "recyclable": true
      }]
    },
    "sustainability": {
      "repairability_score": 8.5,
      "energy_rating": "A",
      "lifetime_expectancy": "10 years"
    }
  }
}
```

### Story: Bearing Replacement
```json
{
  "id": "story:repair/waf28480/bearing-replacement/2024-03",
  "thing_id": "thing:appliance/bosch/waf28480/eu",
  "data": {
    "type": "repair",
    "title": {
      "default": "Drum Bearing Replacement - Complete Success",
      "translations": {
        "de": "Lagertausch - Vollständig Erfolgreich"
      }
    },
    "author": {
      "name": "Berlin Repair Café",
      "expertise": ["Appliance Repair", "Mechanical"],
      "certifications": ["Professional Repairer"]
    },
    "metadata": {
      "difficulty": "HARD",
      "time_estimate": {
        "duration": 180,
        "unit": "minutes"
      },
      "cost_estimate": {
        "amount": 45,
        "currency": "EUR"
      }
    },
    "procedure": {
      "steps": [{
        "order": 1,
        "description": {
          "default": "Remove back panel and disconnect power connections"
        },
        "warnings": ["Ensure power is disconnected"],
        "media": [{
          "uri": "image:repair/waf28480/back-panel",
          "type": "image",
          "caption": "Back panel removal points"
        }]
      }]
    },
    "environmental_impact": {
      "waste_prevented": {
        "amount": 72.8,
        "unit": "kg"
      },
      "cost_saved": {
        "amount": 400,
        "currency": "EUR"
      }
    }
  }
}
```

### Guide: Bearing Replacement Manual
```json
{
  "id": "guide:repair/washing-machine/bearing-replacement",
  "data": {
    "type": {
      "primary": "manual",
      "secondary": "repair"
    },
    "title": {
      "default": "Front-Load Washer Bearing Replacement Guide"
    },
    "coverage": {
      "things": ["thing:appliance/bosch/waf28480/eu"],
      "models": ["WAF28480", "WAF28470"],
      "regions": ["EU"]
    },
    "content": {
      "requirements": {
        "skills": ["Mechanical assembly", "Heavy lifting"],
        "tools": ["Bearing puller", "Socket set", "Torque wrench"],
        "materials": ["6206 bearing kit", "Seal kit"]
      }
    }
  }
}
```

### Resource: Original Service Manual
```json
{
  "id": "resource:manual/bosch/waf28480-service",
  "data": {
    "type": "document",
    "title": {
      "default": "WAF28480 Service Manual"
    },
    "source": {
      "url": {
        "primary": "https://www.bosch-home.com/manuals/waf28480",
        "archive": {
          "wayback": "https://web.archive.org/web/20240327/https://www.bosch-home.com/manuals/waf28480",
          "archived_date": "2024-03-27",
          "status": "AVAILABLE"
        }
      },
      "publisher": "Bosch Home Appliances",
      "publication_date": "2022-01-15"
    }
  }
}
```

## Example Set 2: Smartphone Repair

### Thing: Smartphone
```json
{
  "id": "thing:device/fairphone/fp5/eu",
  "data": {
    "name": {
      "default": "Fairphone 5"
    },
    "manufacturer": {
      "name": "Fairphone",
      "website": {
        "primary": "https://www.fairphone.com/",
        "archive": {
          "wayback": "https://web.archive.org/web/20240327/https://www.fairphone.com/",
          "archived_date": "2024-03-27"
        }
      }
    },
    "model": {
      "name": "FP5",
      "year": 2023
    },
    "sustainability": {
      "repairability_score": 9.3,
      "lifetime_expectancy": "8 years"
    }
  }
}
```

### Story: Screen Replacement
```json
{
  "id": "story:repair/fp5/screen-replacement/2024-02",
  "thing_id": "thing:device/fairphone/fp5/eu",
  "data": {
    "type": "repair",
    "title": {
      "default": "Screen Replacement - First Try Success"
    },
    "metadata": {
      "difficulty": "EASY",
      "time_estimate": {
        "duration": 15,
        "unit": "minutes"
      }
    }
  }
}
```

### Guide: Screen Replacement
```json
{
  "id": "guide:repair/fairphone/screen-replacement",
  "data": {
    "type": {
      "primary": "tutorial",
      "secondary": "repair"
    },
    "title": {
      "default": "Official FP5 Screen Replacement Guide"
    },
    "source": {
      "type": "manufacturer",
      "author": "Fairphone"
    }
  }
}
```

## Example Set 3: Bicycle Repair

### Thing: City Bicycle
```json
{
  "id": "thing:vehicle/gazelle/cittye/nl",
  "data": {
    "name": {
      "default": "Gazelle CityGo E-bike",
      "translations": {
        "nl": "Gazelle CityGo E-bike"
      }
    },
    "manufacturer": {
      "name": "Gazelle",
      "website": {
        "primary": "https://www.gazelle.nl",
        "archive": {
          "wayback": "https://web.archive.org/web/20240327/https://www.gazelle.nl",
          "archived_date": "2024-03-27"
        }
      }
    }
  }
}
```

### Story: Battery Reconditioning
```json
{
  "id": "story:repair/gazelle/battery-recondition",
  "thing_id": "thing:vehicle/gazelle/cittye/nl",
  "data": {
    "type": "repair",
    "title": {
      "default": "Battery Pack Cell Replacement"
    },
    "metadata": {
      "difficulty": "EXPERT",
      "warnings": ["High voltage", "Fire risk"]
    }
  }
}
```

### Guide: Battery Safety
```json
{
  "id": "guide:safety/ebike-battery-handling",
  "data": {
    "type": {
      "primary": "manual",
      "secondary": "safety"
    },
    "title": {
      "default": "E-bike Battery Safety Guidelines"
    }
  }
}
```

## Example Relationships

### Component Relationship
```json
{
  "id": "rel:component/waf28480-bearing",
  "data": {
    "source": {
      "type": "thing",
      "uri": "thing:appliance/bosch/waf28480/eu"
    },
    "target": {
      "type": "thing",
      "uri": "thing:part/generic/bearing-6206"
    },
    "relationship_type": {
      "primary": "component",
      "subtype": "essential"
    }
  }
}
```

### Guide-Story Relationship
```json
{
  "id": "rel:documentation/bearing-replacement",
  "data": {
    "source": {
      "type": "story",
      "uri": "story:repair/waf28480/bearing-replacement/2024-03"
    },
    "target": {
      "type": "guide",
      "uri": "guide:repair/washing-machine/bearing-replacement"
    },
    "relationship_type": {
      "primary": "reference",
      "subtype": "implementation"
    }
  }
}
```
