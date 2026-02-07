# fnanfne.github.io

## MakerMall Community Restore - SQL Plan (Legacy Mirror)

This repo will track the MakerMall community backend work. The immediate goal is to mirror the legacy behavior using SQL storage so the RWK client can authenticate, upload/share levels, and post comments without requiring client changes. Modernization can happen after the legacy-compatible flow is stable.

### Near-term milestones

1. **Database schema (legacy mirror)**
   - Users/accounts
   - Sessions/tokens (if required by the client)
   - Levels (metadata, stats, tags, avatars)
   - Comments
   - Upload/share audit data (if needed for parity)

2. **Endpoint parity**
   - Account creation & login endpoints
   - Upload/share flow (LevelSharing_UploadLevelNoPreview)
   - Comment creation and retrieval
   - RML responses matching legacy expectations

3. **Operational notes**
   - Keep responses compatible with existing RWK parsing
   - Avoid client changes during the parity phase
   - Log every request for debugging and verification
