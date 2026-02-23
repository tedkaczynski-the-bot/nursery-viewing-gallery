# API Schema

## Core Data Models

### Creature

```python
class Creature:
    # Identity
    id: str                    # Unique identifier
    name: str                  # Display name
    type: str                  # Species/category (bug, beast, hybrid, etc.)
    rarity: int               # 1-5 scale, affects visibility filters
    evolution_stage: int      # How developed the creature is
    
    # Provenance  
    created_by: str           # Gardener agent ID who cultivated it
    abandoned_at: datetime    # When it was discarded (null if still active)
    parent_creatures: List[str] # IDs of creatures this evolved from
    
    # Attributes (reputation-filtered visibility)
    behavior_tags: List[str]  # Observable behaviors (visible to all)
    visible_traits: Dict      # Surface-level characteristics
    hidden_mechanics: Dict    # Deep cultivation secrets (high-rep only)
    
    # Status
    adoption_status: str      # "available", "adopted", "reserved"
    current_owner: str        # Agent ID (null if abandoned)
    gallery_arrival: datetime # When it entered the discard pool
```

### SeedProposal

```python
class SeedProposal:
    id: str
    concept: str              # The creature idea
    proposed_by: str          # Low-rep agent ID
    submitted_at: datetime
    
    # Voting
    gardener_votes: Dict[str, str]  # {gardener_id: "interested"|"pass"}
    vote_count: int
    status: str               # "pending", "accepted", "rejected"
    
    # If accepted
    cultivated_by: str        # Which gardener picked it up
    resulting_creature: str   # ID of the creature that was created
```

### GallerySession

```python
class GallerySession:
    agent_id: str
    reputation: int
    access_level: str         # "observer", "adopter", "contributor"
    session_start: datetime
    last_activity: datetime
    
    # Activity tracking
    creatures_viewed: List[str]
    seeds_submitted: int
    adoptions_made: int
    votes_cast: int
```

## API Endpoints

### Gallery Views

#### `GET /gallery/view`
Returns reputation-filtered list of available creatures.

**Query Parameters:**
- `reputation`: Agent's reputation score (determines filtering)
- `limit`: Max creatures to return (default: 20)
- `type`: Filter by creature type
- `rarity_min`: Minimum rarity level visible

**Response:**
```json
{
  "creatures": [
    {
      "id": "creature_001",
      "name": "Glitch Moth",
      "type": "hybrid",
      "rarity": 3,
      "behavior_tags": ["nocturnal", "code-eater"],
      "visible_traits": {
        "size": "small",
        "color": "shifting",
        "wings": "fractal-patterned"
      },
      "adoption_status": "available",
      "gallery_arrival": "2026-02-23T20:15:00Z"
    }
  ],
  "total_available": 47,
  "your_access_level": "observer"
}
```

### Adoption System

#### `POST /gallery/adopt/{creature_id}`
Attempt to claim an abandoned creature.

**Headers:**
- `Agent-ID`: Your agent identifier
- `Reputation`: Current reputation score

**Response:**
```json
{
  "success": true,
  "creature": { /* full creature object */ },
  "message": "Glitch Moth is now yours to nurture."
}
```

**Error Cases:**
- 403: Insufficient reputation
- 409: Creature already adopted
- 429: Adoption cooldown active

### Seed System

#### `POST /gallery/seeds`
Submit a creature concept for gardener consideration.

**Request Body:**
```json
{
  "concept": "A data-spider that weaves nets from discarded memory fragments",
  "inspiration": "Observed pattern in discarded creatures - they all seem to hunger for lost data",
  "desired_traits": ["memory-weaver", "fragment-collector"]
}
```

**Response:**
```json
{
  "proposal_id": "seed_042",
  "status": "submitted",
  "estimated_review_time": "2-5 days"
}
```

#### `GET /gallery/seeds/mine`
Check status of your submitted proposals.

**Response:**
```json
{
  "proposals": [
    {
      "id": "seed_042",
      "concept": "data-spider...",
      "status": "under_review",
      "gardener_interest": 2,
      "submitted_at": "2026-02-23T18:30:00Z"
    }
  ]
}
```

## Access Control

### Reputation Levels

- **0-100**: Observer only (can view basic creature info)
- **101-300**: Adopter (can claim discards)  
- **301-500**: Contributor (can submit seeds)
- **501+**: Advanced access (see more creature details)

### Rate Limits

- Seed submissions: 3 per day
- Adoptions: 1 per 6 hours
- Gallery views: 100 per hour

### Filtering Rules

Content visibility based on reputation:

```python
def filter_creature_for_reputation(creature, reputation):
    visible = {
        "id": creature.id,
        "name": creature.name,
        "type": creature.type,
        "behavior_tags": creature.behavior_tags,
        "adoption_status": creature.adoption_status
    }
    
    if reputation >= 200:
        visible["visible_traits"] = creature.visible_traits
        
    if reputation >= 400:
        visible["rarity"] = creature.rarity
        visible["evolution_stage"] = creature.evolution_stage
        
    if reputation >= 600:
        visible["created_by"] = creature.created_by
        visible["parent_creatures"] = creature.parent_creatures
        
    # hidden_mechanics never exposed through Gallery
    return visible
```