float stormPeriod = fPeriodCycle * 5.0;

float cycle = floor(Time / stormPeriod);
float stormTime = frac(Time / stormPeriod) * stormPeriod;

float stormSeed = hash11(cycle + 17.3);
float cycle_seed = hash11(seed + stormSeed * 37.1);

// Random burst timing and length
float burstStart = hash11(stormSeed + 3.1) * stormPeriod * 0.3;
float burstLength = lerp(0.1, 0.5, hash11(stormSeed + 7.3)) * stormPeriod;

// Random number of participating lightning elements
float probability = lerp(0.15, 0.65, stormSeed);

if (hash11(cycle_seed + 5.3) > probability)
    return State;

// Individual lightning timing inside the burst
float flashStart = burstStart + hash11(cycle_seed + 9.1) * burstLength;

float cycle_time = stormTime - flashStart;

if (cycle_time < 0.0 || cycle_time > Duration * 1.1)
    return State;

float flash_life = cycle_time / Duration;




ggggggffg




fn splitByUVID obj keepOriginal:false =
(
    local channel = 3
    local tolerance = 0.000001

    local ids = #()
    local faceGroups = #()
    local newObjects = #()

    if classof obj != Editable_Poly do
        throw "Object must be an Editable Poly"

    if not (polyop.getMapSupport obj channel) do
        throw "UV Channel 3 does not exist"

    -- Group faces by UV ID
    for f = 1 to polyop.getNumFaces obj do
    (
        local mapFace = polyop.getMapFace obj channel f
        local uv = polyop.getMapVert obj channel mapFace[1]
        local id = uv.y

        local groupIndex = 0

        -- Find existing ID
        for g = 1 to ids.count do
        (
            if abs(ids[g] - id) < tolerance do
            (
                groupIndex = g
                exit
            )
        )

        -- Create group if ID is new
        if groupIndex == 0 do
        (
            append ids id
            append faceGroups #{}
            groupIndex = ids.count
        )

        faceGroups[groupIndex][f] = true
    )

    -- Get or create destination layer
    local targetLayer = LayerManager.getLayerFromName "VegetationTemp"

    if targetLayer == undefined do
        targetLayer = LayerManager.newLayerFromName "VegetationTemp"

    -- Detach one object per ID
    for g = 1 to ids.count do
    (
        local newName = uniqueName (obj.name + "_ID_" + (ids[g] as string))

        local success = polyop.detachFaces obj faceGroups[g] \
            delete:false asNode:true name:newName

        if not success do
            throw "Failed to detach faces"

        local newObj = getNodeByName newName

        targetLayer.addNode newObj
        append newObjects newObj
    )

    -- Remove original object
    if not keepOriginal do delete obj

    newObjects
)








kkkkkkkkkkkkkkkk





float CycleDuration = 0.8;
float FlashDuration = 0.2;

int MinBurstCount = 1;
int MaxBurstCount = 4;

float MinFlashSpacing = 0.03;
float MaxFlashSpacing = 0.12;

float SilenceChance = 0.25;


LightningState GetLightningState(
    uint ElementID,
    float Time)
{
    LightningState State;

    State.PositionWS = float3(0, 0, 0);
    State.Intensity = 0.0;
    State.Active = 0.0;

    uint Count = (uint)max(LightningCount, 0);

    if (Count == 0 || ElementID >= Count)
        return State;

    float Period = max(CycleDuration, 0.001);
    float Duration = clamp(FlashDuration, 0.0001, Period * 0.95);

    // Shared storm cycle.
    float GlobalTime = max(Time, 0.0);
    uint Cycle = (uint)floor(GlobalTime / Period);
    float CycleTime = frac(GlobalTime / Period) * Period;

    uint Seed = Hash(Cycle + 12345u);

    // Random silence between bursts.
    if (Random01(Seed + 11u) < saturate(SilenceChance))
        return State;

    // Random number of flashes per burst.
    uint MinCount = (uint)clamp(MinBurstCount, 1, (int)Count);
    uint MaxCount = (uint)clamp(MaxBurstCount, (int)MinCount, (int)Count);

    uint BurstCount = MinCount + (uint)(
        Random01(Seed + 23u) * (MaxCount - MinCount + 1u)
    );

    // Select elements.
    uint FirstElement = Hash(Seed + 37u) % Count;
    uint BurstIndex = (ElementID + Count - FirstElement) % Count;

    if (BurstIndex >= BurstCount)
        return State;

    // Random spacing between flashes.
    float Spacing = lerp(
        MinFlashSpacing,
        MaxFlashSpacing,
        Random01(Seed + 53u)
    );

    Spacing = clamp(
        Spacing, 0.0,
        (Period - Duration) / max((float)BurstCount - 1.0, 1.0)
    );

    // Random burst start.
    float BurstDuration = (BurstCount - 1u) * Spacing + Duration;

    float BurstStart = Random01(Seed + 71u) *
                       max(Period - BurstDuration, 0.0);

    float FlashTime = CycleTime - BurstStart - BurstIndex * Spacing;

    if (FlashTime < 0.0 || FlashTime >= Duration)
        return State;

    // Random position.
    uint ElementSeed = Hash(Seed ^ Hash(ElementID + 97u));

    State.PositionWS = lerp(
        VolumeMinWS,
        VolumeMaxWS,
        Random3(ElementSeed)
    );

    // Intensity.
    float T = FlashTime / Duration;

    State.Intensity =
        smoothstep(0.0, 0.05, T) *
        (1.0 - smoothstep(0.15, 1.0, T));

    State.Active = 1.0;

    return State;
}





lol





float2 GetWorldUV(
    float3 WorldPos,
    float3 PointPos,
    float3 CameraPos,
    float Tiling)
{
    float3 Ray = WorldPos - CameraPos;

    float T = (PointPos.z - CameraPos.z) / Ray.z;

    float2 HitPos = CameraPos.xy + Ray.xy * T;

    return (HitPos - PointPos.xy) * Tiling + 0.5;
}





// ============================================================
// LIGHTNING VOLUME SYSTEM
// ============================================================

#define LIGHTNING_COUNT 20

// Shared parameters (identical in both materials).
float3 VolumeMinWS;
float3 VolumeMaxWS;

float CycleDuration = 1.5;
float FlashDuration = 0.15;

// Lightning material parameters.
float3 LightningColor = float3(0.6, 0.8, 1.0);
float LightningEmissive = 10.0;

// Plane material parameters.
float3 LightColor = float3(0.6, 0.8, 1.0);
float LightIntensity = 5.0;
float LightRadius = 300.0;
float LightFalloff = 2.0;


// ============================================================
// SHARED RANDOM FUNCTIONS
// ============================================================

uint Hash(uint x)
{
    x ^= x >> 16;
    x *= 0x7feb352du;
    x ^= x >> 15;
    x *= 0x846ca68bu;
    x ^= x >> 16;

    return x;
}

float Random01(uint Seed)
{
    return float(Hash(Seed) >> 8) / 16777216.0;
}

float3 Random3(uint Seed)
{
    return float3(
        Random01(Seed + 13u),
        Random01(Seed + 37u),
        Random01(Seed + 71u)
    );
}


// ============================================================
// SHARED LIGHTNING STATE
// ============================================================

struct LightningState
{
    float3 PositionWS;
    float Intensity;
    float Active;
};


// ============================================================
// SHARED LIGHTNING ANIMATION
// Used by both materials.
// ============================================================

LightningState GetLightningState(
    uint ElementID,
    float Time)
{
    LightningState State;

    State.PositionWS = float3(0, 0, 0);
    State.Intensity = 0.0;
    State.Active = 0.0;

    // Deterministic element seed.
    uint Seed = Hash(ElementID);

    // Timing.
    float Period = max(CycleDuration, 0.001);

    float Duration = clamp(
        FlashDuration,
        0.0001,
        Period * 0.95
    );

    // Independent time offset per element.
    float TimeOffset = Random01(Seed) * Period;
    float LocalTime = max(Time, 0.0) + TimeOffset;

    // Current cycle and time inside that cycle.
    float Cycle = floor(LocalTime / Period);
    float CycleTime = frac(LocalTime / Period) * Period;

    // Inactive lightning.
    if (CycleTime >= Duration)
        return State;

    // New random seed for every activation.
    uint CycleSeed = Hash(
        Seed ^ Hash((uint)Cycle)
    );

    // Random position inside world-space volume.
    State.PositionWS = lerp(
        VolumeMinWS,
        VolumeMaxWS,
        Random3(CycleSeed)
    );

    // Normalized flash lifetime.
    float T = CycleTime / Duration;

    // Fast illumination and slower disappearance.
    float FadeIn = smoothstep(0.0, 0.05, T);
    float FadeOut = 1.0 - smoothstep(0.15, 1.0, T);

    State.Intensity = FadeIn * FadeOut;
    State.Active = 1.0;

    return State;
}


// ============================================================
// SHADER 01 - LIGHTNING MESH
// ============================================================
//
// UV02.x = Pivot X
// UV02.y = Pivot Y
// UV03.x = Pivot Z
// UV03.y = Element ID (0 to 19)
//
// ============================================================


// ------------------------------------------------------------
// LIGHTNING VERTEX FUNCTION (PRETRANSFORM)
// ------------------------------------------------------------

void LightningVertex(
    inout float3 PositionOS,
    float2 UV02,
    float2 UV03,
    float4x4 WorldToObject,
    float Time,
    out float Intensity)
{
    // Reconstruct individual element pivot.
    float3 PivotOS = float3(UV02.xy, UV03.x);

    // Read baked element ID.
    uint ElementID = (uint)round(UV03.y);

    // Get synchronized lightning state.
    LightningState Lightning = GetLightningState(
        ElementID,
        Time
    );

    Intensity = Lightning.Intensity;

    // When inactive, remain at original position.
    if (Lightning.Active == 0.0)
        return;

    // Convert target world position into object space.
    float3 TargetOS = mul(
        WorldToObject,
        float4(Lightning.PositionWS, 1.0)
    ).xyz;

    // Move the element by its individual pivot.
    PositionOS += TargetOS - PivotOS;
}


// ------------------------------------------------------------
// LIGHTNING PIXEL FUNCTION
// ------------------------------------------------------------

float3 LightningPixel(float Intensity)
{
    return LightningColor *
           LightningEmissive *
           Intensity;
}


// ============================================================
// SHADER 02 - FAKE SPHERICAL LIGHTING PLANE
// ============================================================


// ------------------------------------------------------------
// SPHERICAL LIGHT ATTENUATION
// ------------------------------------------------------------

float SphereLightAttenuation(
    float3 PositionWS,
    float3 LightPositionWS)
{
    float3 Delta = PositionWS - LightPositionWS;

    float Radius = max(LightRadius, 0.001);

    float DistanceSquared = dot(Delta, Delta);
    float RadiusSquared = Radius * Radius;

    // Early exit outside light volume.
    if (DistanceSquared >= RadiusSquared)
        return 0.0;

    float Distance = sqrt(DistanceSquared);

    // Normalized spherical attenuation.
    float Attenuation = saturate(
        1.0 - Distance / Radius
    );

    return pow(
        Attenuation,
        max(LightFalloff, 0.001)
    );
}


// ------------------------------------------------------------
// PLANE LIGHTING PIXEL FUNCTION
// ------------------------------------------------------------

float3 LightningPlanePixel(
    float3 PositionWS,
    float Time)
{
    float3 TotalLight = float3(0, 0, 0);

    // Reconstruct all lightning elements.
    [loop]
    for (uint ID = 0; ID < LIGHTNING_COUNT; ID++)
    {
        // Exactly the same state as the lightning mesh.
        LightningState Lightning = GetLightningState(
            ID,
            Time
        );

        // Skip inactive lights.
        if (Lightning.Active == 0.0)
            continue;

        // Calculate spherical light attenuation.
        float Attenuation = SphereLightAttenuation(
            PositionWS,
            Lightning.PositionWS
        );

        // Accumulate synchronized lighting.
        TotalLight +=
            LightColor *
            LightIntensity *
            Lightning.Intensity *
            Attenuation;
    }

    return TotalLight;
}


// ============================================================
// USAGE EXAMPLES
// ============================================================


// ------------------------------------------------------------
// SHADER 01 - LIGHTNING MESH VERTEX SHADER
// ------------------------------------------------------------

/*

float Intensity;

LightningVertex(
    PositionOS,
    UV02,
    UV03,
    WorldToObject,
    Time,
    Intensity
);

// Pass intensity from vertex to pixel shader.
Output.LightningIntensity = Intensity;

*/


// ------------------------------------------------------------
// SHADER 01 - LIGHTNING MESH PIXEL SHADER
// ------------------------------------------------------------

/*

float3 Emissive = LightningPixel(
    Input.LightningIntensity
);

// Optional lightning texture.
Emissive *= LightningTexture.Sample(
    LinearSampler,
    Input.UV
).r;

*/


// ------------------------------------------------------------
// SHADER 02 - PLANE PIXEL SHADER
// ------------------------------------------------------------

/*

float3 Emissive = LightningPlanePixel(
    PositionWS,
    Time
);

*/







m
m


m

l
l// ============================================================
// PARAMETERS
// ============================================================

float3 VolumeMinWS;
float3 VolumeMaxWS;

float CycleDuration = 1.5;
float FlashDuration = 0.15;

float3 EmissiveColor = float3(0.6, 0.8, 1.0);
float EmissiveIntensity = 10.0;


// ============================================================
// RANDOM FUNCTIONS
// ============================================================

uint Hash(uint x)
{
    x ^= x >> 16;
    x *= 0x7feb352du;
    x ^= x >> 15;
    x *= 0x846ca68bu;
    x ^= x >> 16;

    return x;
}

float Random01(uint seed)
{
    return float(Hash(seed) >> 8) / 16777216.0;
}

float3 Random3(uint seed)
{
    return float3(
        Random01(seed + 13u),
        Random01(seed + 37u),
        Random01(seed + 71u)
    );
}

uint GetElementSeed(float3 pivot)
{
    uint3 bits = asuint(pivot);

    return Hash(
        Hash(bits.x) ^
        Hash(bits.y + 31u) ^
        Hash(bits.z + 73u)
    );
}


// ============================================================
// LIGHTNING ANIMATION
// ============================================================

void AnimateLightning(
    inout float3 PositionOS,
    float2 UV02,
    float2 UV03,
    float4x4 ObjectToWorld,
    float4x4 WorldToObject,
    float Time,
    out float Intensity)
{
    Intensity = 0.0;

    // Reconstruct baked element pivot.
    float3 PivotOS = float3(UV02.xy, UV03.x);

    // Unique deterministic seed per element.
    uint Seed = GetElementSeed(PivotOS);

    // Timing.
    float Period = max(CycleDuration, 0.001);
    float Duration = clamp(
        FlashDuration,
        0.0001,
        Period * 0.95
    );

    // Desynchronize each element.
    float TimeOffset = Random01(Seed) * Period;
    float LocalTime = Time + TimeOffset;

    // Current animation cycle.
    float Cycle = floor(LocalTime / Period);
    float CycleTime = frac(LocalTime / Period) * Period;

    // Inactive: retain original position and zero intensity.
    if (CycleTime >= Duration)
        return;

    // Generate a new seed every activation.
    uint CycleSeed = Hash(
        Seed ^ Hash((uint)Cycle)
    );

    // Generate random position inside world-space volume.
    float3 TargetWS = lerp(
        VolumeMinWS,
        VolumeMaxWS,
        Random3(CycleSeed)
    );

    // Transform target position into object space.
    float3 TargetOS = mul(
        WorldToObject,
        float4(TargetWS, 1.0)
    ).xyz;

    // Translate element using its individual pivot.
    PositionOS += TargetOS - PivotOS;

    // Normalized flash lifetime.
    float T = CycleTime / Duration;

    // Fast illumination, slower disappearance.
    float FadeIn = smoothstep(0.0, 0.05, T);
    float FadeOut = 1.0 - smoothstep(0.15, 1.0, T);

    Intensity = FadeIn * FadeOut;
}


// ============================================================
// EMISSIVE
// ============================================================

float3 GetLightningEmissive(float Intensity)
{
    return EmissiveColor *
           EmissiveIntensity *
           Intensity;
}


// ============================================================
// VERTEX SHADER USAGE
// ============================================================

// Inside your pretransform vertex shader:

/*
float LightningIntensity;

AnimateLightning(
    PositionOS,
    UV02,
    UV03,
    ObjectToWorld,
    WorldToObject,
    Time,
    LightningIntensity
);

Output.LightningIntensity = LightningIntensity;
*/


// ============================================================
// PIXEL SHADER USAGE
// ============================================================

/*
float3 Emissive = GetLightningEmissive(
    Input.LightningIntensity
);
*/





//--///--





float GetWaterEndFogMask(
    float3 cameraWS,
    float3 planeWS,
    float waterY,
    float waterEndZ,
    float fadeDistance,
    float fogHeight)
{
    // Ray through the current pixel.
    // No normalization necessary.
    float3 ray = planeWS - cameraWS;

    // Assumes water extends toward +Z.
    if (ray.z <= 0.00001 || waterEndZ <= cameraWS.z)
        return 0.0;

    // Intersection with vertical plane Z = waterEndZ.
    float yAtEnd = cameraWS.y
        + (waterEndZ - cameraWS.z) * ray.y / ray.z;

    // ABOVE WATER:
    // White at the edge, fades to black at +fogHeight.
    if (yAtEnd >= waterY)
    {
        return 1.0 - smoothstep(
            waterY,
            waterY + fogHeight,
            yAtEnd
        );
    }

    // BELOW EDGE:
    // Find where the ray intersects the horizontal water.
    if (ray.y >= -0.00001)
        return 0.0;

    float zAtWater = cameraWS.z
        + (waterY - cameraWS.y) * ray.z / ray.y;

    // Last fadeDistance units before the water ends.
    return smoothstep(
        waterEndZ - fadeDistance,
        waterEndZ,
        zAtWater
    );
}











-----



float2 ProjectXY(
    float3 WorldPos,
    float3 CameraPos,
    float PlaneZ,
    float NoiseScale)
{
    float t = (PlaneZ - CameraPos.z) /
              (WorldPos.z - CameraPos.z);

    float2 xy = lerp(CameraPos.xy, WorldPos.xy, t);

    return xy * NoiseScale;
}

float2 uv0 = ProjectXY(WorldPos, CameraPos,    0.0, 0.01);
float2 uv1 = ProjectXY(WorldPos, CameraPos, -100.0, 0.01);
float2 uv2 = ProjectXY(WorldPos, CameraPos, -200.0, 0.01);

float n0 = NoiseTex.Sample(LinearSampler, uv0).r;
float n1 = NoiseTex.Sample(LinearSampler, uv1).r;
float n2 = NoiseTex.Sample(LinearSampler, uv2).r;






m-----//-






float4 main(PS_INPUT i) : SV_Target
{
float4 vPrev = texHistory.Sample(samplerHistory, i.vTex0 + UV_DISPLACEMENT);
uint uImpulses = 0;
float2 vTotalDir = float2(0.0f, 0.0f);

for (uint j = 0; j < NUM_IMPULSES; ++j)
{
float2 vDir = vWorld - GET_IMPULSE_POS(j);
float fSqrDist = 1.0f - saturate(dot(vDir, vDir) * GET_IMPULSE_RCP_RADIUS(j));
vTotalDir += vDir * fSqrDist;
uImpulses += (fSqrDist > 0.0f) ? 1 : 0;
}

float2 vRetDir;
float fDistance;
float fRetPower;

if (uImpulses > 0)
{
float2 vCenterOffset = vTotalDir / float(uImpulses);
vRetDir = TrailMap_PackDir(normalize(vCenterOffset));
fDistance = saturate(length(vCenterOffset) / MAX_IMPULSE_LENGTH);
fRetPower = 1.0f;
}
else
{
vRetDir = TrailMap_GetPackedDir(vPrev);
fDistance = saturate(vPrev.b - DECAY);
fRetPower = saturate(TrailMap_GetPower(vPrev) - DECAY);
}

float4 vRet;
vRet.xy = vRetDir;
vRet.b = fDistance;
vRet.a = fRetPower;
return vRet;
}






static const float MIN_POWER         = 0.01f;
static const float CENTER_EPSILON    = 0.05f;
static const float CENTER_EPSILON_SQ = CENTER_EPSILON * CENTER_EPSILON;


// ============================================================================
// HELPERS
// ============================================================================

bool HasImpulse(float3 sample)
{
    return sample.z > MIN_POWER;
}


float3 GetCenter(float3 samplePoint, float3 sample)
{
    return float3(
        samplePoint.xy + sample.xy,
        0.0f
    );
}


bool SameCenter(float3 A, float3 B)
{
    float2 delta = A.xy - B.xy;

    return dot(delta, delta) <= CENTER_EPSILON_SQ;
}


// ============================================================================
// TEST ONE CENTER
//
// A      = original 3D point
// X      = center we want to test: C, D1, D2...
// Source = point where X was discovered
//
// For C:
//      X      = C
//      Source = B
//
// For D1:
//      X      = D1
//      Source = point where D1 was found
//
// Returns true if X reaches A.
//
// If another impulse is found:
//      D1 / D2 are returned so we can test them afterwards.
// ============================================================================

bool TestCenter(
    float3 A,
    float3 X,
    float3 Source,

    out float3 D1,
    out float3 D1Source,
    out float  D1Power,

    out float3 D2,
    out float3 D2Source,
    out float  D2Power)
{
    D1 = 0.0f;
    D1Source = 0.0f;
    D1Power = 0.0f;

    D2 = 0.0f;
    D2Source = 0.0f;
    D2Power = 0.0f;


    // ------------------------------------------------------------------------
    // XA = full 3D vector from candidate X to original point A.
    //
    // R = how far X must reach to contain A.
    // ------------------------------------------------------------------------

    float3 XA = A - X;

    float R = length(XA);


    // ------------------------------------------------------------------------
    // Direction on Z=0 from X toward the point where X was discovered.
    // ------------------------------------------------------------------------

    float2 XS = Source.xy - X.xy;

    float xsLengthSq = dot(XS, XS);

    float2 XSDir;

    if (xsLengthSq > 1e-8f)
    {
        XSDir = XS * rsqrt(xsLengthSq);
    }
    else
    {
        XSDir = float2(1.0f, 0.0f);
    }


    // ========================================================================
    // FIRST SIDE
    //
    // P1 is exactly distance R from X.
    // ========================================================================

    float3 P1 = float3(
        X.xy + XSDir * R,
        0.0f
    );


    float3 sampleP1 = SamplePoint(P1);


    // ------------------------------------------------------------------------
    // Nothing.
    //
    // Simple first-version rule:
    // X is OUT.
    // ------------------------------------------------------------------------

    if (!HasImpulse(sampleP1))
    {
        return false;
    }
    else
    {
        float3 centerP1 = GetCenter(P1, sampleP1);


        // --------------------------------------------------------------------
        // P1 gives X.
        //
        // distance(X,P1) == distance(X,A)
        //
        // Therefore X reaches A.
        // --------------------------------------------------------------------

        if (SameCenter(centerP1, X))
        {
            return true;
        }
        else
        {
            // ----------------------------------------------------------------
            // P1 gives another center.
            //
            // Call it D1.
            // X may simply be hidden here.
            // ----------------------------------------------------------------

            D1 = centerP1;
            D1Source = P1;
            D1Power = sampleP1.z;


            // ================================================================
            // SECOND / OPPOSITE SIDE
            // ================================================================

            float3 P2 = float3(
                X.xy - XSDir * R,
                0.0f
            );


            float3 sampleP2 = SamplePoint(P2);


            // ---------------------------------------------------------------
            // Opposite side empty.
            //
            // X is OUT.
            // Keep D1 for later.
            // ---------------------------------------------------------------

            if (!HasImpulse(sampleP2))
            {
                return false;
            }
            else
            {
                float3 centerP2 = GetCenter(P2, sampleP2);


                // -----------------------------------------------------------
                // Opposite side gives X.
                //
                // X reaches A.
                // -----------------------------------------------------------

                if (SameCenter(centerP2, X))
                {
                    return true;
                }
                else
                {
                    // -------------------------------------------------------
                    // Opposite side gives something else.
                    //
                    // If it is NOT the same D1, call it D2.
                    // -------------------------------------------------------

                    if (!SameCenter(centerP2, D1))
                    {
                        D2 = centerP2;
                        D2Source = P2;
                        D2Power = sampleP2.z;
                    }


                    return false;
                }
            }
        }
    }
}


// ============================================================================
// MAIN SEARCH
//
// Explicitly:
//
//      B -> C
//      test C
//
//      if C fails and found D1:
//          test D1
//
//      if C fails and found D2:
//          test D2
//
// No loops yet.
// ============================================================================

bool FindTrailImpulse(
    float3 worldPos,
    out float3 impulseCenter,
    out float impulsePower)
{
    impulseCenter = 0.0f;
    impulsePower = 0.0f;


    // ========================================================================
    // A
    // ========================================================================

    float3 A = worldPos;


    // ========================================================================
    // B = projection of A onto Z = 0
    // ========================================================================

    float3 B = float3(
        A.xy,
        0.0f
    );


    // ========================================================================
    // SAMPLE B
    // ========================================================================

    float3 sampleB = SamplePoint(B);


    if (!HasImpulse(sampleB))
    {
        // B found nothing.
        return false;
    }
    else
    {
        // ====================================================================
        // C = B + offset stored in RG
        // ====================================================================

        float3 C = GetCenter(B, sampleB);

        float CPower = sampleB.z;


        // --------------------------------------------------------------------
        // Named vectors exactly matching the concept:
        // --------------------------------------------------------------------

        float3 BA = A - B;
        float3 BC = C - B;
        float3 CA = A - C;


        // ====================================================================
        // Variables for centers discovered while testing C.
        // ====================================================================

        float3 D1;
        float3 D1Source;
        float  D1Power;

        float3 D2;
        float3 D2Source;
        float  D2Power;


        // ====================================================================
        // TEST C
        //
        // C was discovered from B.
        // ====================================================================

        bool insideC = TestCenter(
            A,
            C,
            B,

            D1,
            D1Source,
            D1Power,

            D2,
            D2Source,
            D2Power
        );


        if (insideC)
        {
            impulseCenter = C;
            impulsePower = CPower;

            return true;
        }
        else
        {
            // =================================================================
            // C failed.
            //
            // If we found D1, test it.
            // =================================================================

            if (D1Power > MIN_POWER)
            {
                float3 E1;
                float3 E1Source;
                float  E1Power;

                float3 E2;
                float3 E2Source;
                float  E2Power;


                bool insideD1 = TestCenter(
                    A,
                    D1,
                    D1Source,

                    E1,
                    E1Source,
                    E1Power,

                    E2,
                    E2Source,
                    E2Power
                );


                if (insideD1)
                {
                    impulseCenter = D1;
                    impulsePower = D1Power;

                    return true;
                }
            }


            // =================================================================
            // D1 did not work.
            //
            // If C also discovered a different D2, test D2.
            // =================================================================

            if (D2Power > MIN_POWER)
            {
                float3 E1;
                float3 E1Source;
                float  E1Power;

                float3 E2;
                float3 E2Source;
                float  E2Power;


                bool insideD2 = TestCenter(
                    A,
                    D2,
                    D2Source,

                    E1,
                    E1Source,
                    E1Power,

                    E2,
                    E2Source,
                    E2Power
                );


                if (insideD2)
                {
                    impulseCenter = D2;
                    impulsePower = D2Power;

                    return true;
                }
            }


            // C, D1 and D2 did not confirm.
            return false;
        }
    }
}










A = worldPos
↓
B = (A.xy, 0)
↓
sample B
│
├─ nothing → return false
│
└─ C = B + sample.xy
   │
   ▼
   R = length(A - C)
   Dir = normalize(B - C)
   │
   ▼
   P1 = C + Dir * R
   │
   ▼
   sample P1
   │
   ├─ C
   │   └─ return C
   │
   ├─ nothing
   │   └─ C out
   │
   └─ D1
       │
       ▼
       P2 = C - Dir * R
       │
       ▼
       sample P2
       │
       ├─ C
       │   └─ return C
       │
       ├─ nothing
       │   └─ C out, keep D1
       │
       ├─ D1
       │   └─ C out, keep D1
       │
       └─ different center
           └─ C out, keep D1 + D2

Then:

TestCenter(A, D1, D1Source)
TestCenter(A, D2, D2Source)












// ============================================================================
// SIMPLE TRAILMAP 3D SEARCH - NO LOOPS
//
// SamplePoint(worldPoint) is provided externally:
//
//      float3 sample = SamplePoint(worldPoint);
//
//      sample.xy = direction + magnitude from sample point to impulse center
//                  (already non-normalized, so it is the complete XY offset)
//
//      sample.z  = impulse power
//
// Therefore:
//
//      center.xy = samplePoint.xy + sample.xy
//
// ============================================================================

static const float MIN_POWER          = 0.01f;
static const float CENTER_EPSILON     = 0.05f;
static const float CENTER_EPSILON_SQ  = CENTER_EPSILON * CENTER_EPSILON;


// ============================================================================
// DATA
// ============================================================================

struct Candidate
{
    uint   valid;

    float3 center;          // C, D1, D2...
    float3 discoveredFrom;  // B, B2, B3...
    float  power;
};


struct CandidateTest
{
    uint inside;

    // Other impulses found while testing this candidate.
    Candidate D1;
    Candidate D2;
};


struct SearchResult
{
    uint   found;

    float3 center;
    float  power;
};


// ============================================================================
// HELPERS
// ============================================================================

bool HasImpulse(float3 sample)
{
    return sample.z > MIN_POWER;
}


float3 GetSampleCenter(
    float3 samplePoint,
    float3 sample)
{
    // sample.xy already contains direction + magnitude.
    return float3(
        samplePoint.xy + sample.xy,
        0.0f
    );
}


bool SameCenter(
    float3 A,
    float3 B)
{
    float2 delta = A.xy - B.xy;

    return
        dot(delta, delta) <=
        CENTER_EPSILON_SQ;
}


Candidate MakeCandidate(
    float3 samplePoint,
    float3 sample)
{
    Candidate candidate = (Candidate)0;

    if (!HasImpulse(sample))
        return candidate;

    candidate.valid          = 1;
    candidate.center         = GetSampleCenter(samplePoint, sample);
    candidate.discoveredFrom = samplePoint;
    candidate.power          = sample.z;

    return candidate;
}


// ============================================================================
// TEST ONE CANDIDATE
//
// Example for C:
//
//      A      = original worldPos
//      X      = C
//      Source = B
//
//      XA = A - X
//      R  = length(XA)
//
//      XS = Source - X
//      Dir = normalize(XS.xy)
//
//      P1 = X + Dir * R
//
//      Sample P1:
//
//          X       -> A is inside X
//          Nothing -> X is outside
//          D1      -> test opposite side
//
//      P2 = X - Dir * R
//
//      Sample P2:
//
//          X       -> A is inside X
//          Nothing -> X outside, keep D1
//          D1      -> X outside, keep D1
//          D2      -> X outside, keep D1 + D2
//
// The exact same function works for D:
//
//      X      = D
//      Source = the point where D was discovered
//
// ============================================================================

CandidateTest TestCandidate(
    float3 A,
    Candidate X)
{
    CandidateTest result = (CandidateTest)0;

    if (!X.valid)
        return result;


    // ------------------------------------------------------------------------
    // XA
    //
    // Full 3D distance from candidate center X to original point A.
    // ------------------------------------------------------------------------

    float3 XA = A - X.center;

    float radiusToA =
        length(XA);


    // ------------------------------------------------------------------------
    // XS
    //
    // Direction on Z=0 from X toward the point where X was discovered.
    //
    // For C:
    //      X      = C
    //      Source = B
    //
    // For D1:
    //      X      = D1
    //      Source = B2
    // ------------------------------------------------------------------------

    float2 XS =
        X.discoveredFrom.xy -
        X.center.xy;

    float xsLengthSq =
        dot(XS, XS);

    float2 XSDir;

    if (xsLengthSq > 1e-8f)
        XSDir = XS * rsqrt(xsLengthSq);
    else
        XSDir = float2(1.0f, 0.0f);


    // ========================================================================
    // FIRST SIDE
    //
    // P1 is radiusToA away from X, along the X -> Source line.
    // ========================================================================

    float3 P1 =
        float3(
            X.center.xy +
            XSDir * radiusToA,
            0.0f
        );


    float3 sampleP1 =
        SamplePoint(P1);


    // ------------------------------------------------------------------------
    // Nothing at P1.
    //
    // First/simple rule:
    //      X does not reach A.
    // ------------------------------------------------------------------------

    if (!HasImpulse(sampleP1))
    {
        result.inside = 0;
        return result;
    }


    float3 centerP1 =
        GetSampleCenter(
            P1,
            sampleP1
        );


    // ------------------------------------------------------------------------
    // P1 gives X.
    //
    // distance(X,P1) == distance(X,A)
    //
    // Therefore X reaches A.
    // ------------------------------------------------------------------------

    if (SameCenter(centerP1, X.center))
    {
        result.inside = 1;
        return result;
    }


    // ------------------------------------------------------------------------
    // P1 gives another impulse.
    //
    // Call it D1.
    //
    // X may simply be hidden by D1, so test the opposite side.
    // ------------------------------------------------------------------------

    result.D1 =
        MakeCandidate(
            P1,
            sampleP1
        );


    // ========================================================================
    // OPPOSITE SIDE
    // ========================================================================

    float3 P2 =
        float3(
            X.center.xy -
            XSDir * radiusToA,
            0.0f
        );


    float3 sampleP2 =
        SamplePoint(P2);


    // ------------------------------------------------------------------------
    // Opposite side empty.
    //
    // X is considered outside.
    // D1 remains available.
    // ------------------------------------------------------------------------

    if (!HasImpulse(sampleP2))
    {
        result.inside = 0;
        return result;
    }


    float3 centerP2 =
        GetSampleCenter(
            P2,
            sampleP2
        );


    // ------------------------------------------------------------------------
    // Opposite side gives X.
    //
    // X reaches A.
    // ------------------------------------------------------------------------

    if (SameCenter(centerP2, X.center))
    {
        result.inside = 1;
        return result;
    }


    // ------------------------------------------------------------------------
    // Opposite side gives something else.
    //
    // If it is the same D1, don't store it twice.
    //
    // Otherwise call it D2.
    // ------------------------------------------------------------------------

    if (!SameCenter(centerP2, result.D1.center))
    {
        result.D2 =
            MakeCandidate(
                P2,
                sampleP2
            );
    }


    result.inside = 0;

    return result;
}


// ============================================================================
// COMPLETE FIRST VERSION - NO LOOPS
//
// We explicitly do:
//
//      B -> C
//      test C
//
//      if needed:
//          test D1
//
//      if needed:
//          test D2
//
// New candidates discovered while testing D1/D2 are intentionally NOT
// followed yet. Adding that repetition is the next step where this becomes
// a tiny queue/loop.
// ============================================================================

SearchResult FindTrailImpulse(
    float3 worldPos)
{
    SearchResult result = (SearchResult)0;


    // ========================================================================
    // A
    // Original 3D point.
    // ========================================================================

    float3 A =
        worldPos;


    // ========================================================================
    // B
    // Project A vertically onto Z = 0.
    // ========================================================================

    float3 B =
        float3(
            A.xy,
            0.0f
        );


    // ========================================================================
    // SAMPLE B
    // ========================================================================

    float3 sampleB =
        SamplePoint(B);


    // ------------------------------------------------------------------------
    // B gives nothing.
    // ------------------------------------------------------------------------

    if (!HasImpulse(sampleB))
    {
        result.found = 0;
        return result;
    }
    else
    {
        // ====================================================================
        // B gives C.
        //
        // C = B + sampleB.xy
        // ====================================================================

        Candidate C =
            MakeCandidate(
                B,
                sampleB
            );


        // Useful conceptual vectors:
        //
        // BA = A - B
        // BC = C - B
        // CA = A - C

        float3 BA =
            A - B;

        float3 BC =
            C.center - B;

        float3 CA =
            A - C.center;


        // ====================================================================
        // TEST C
        // ====================================================================

        CandidateTest testC =
            TestCandidate(
                A,
                C
            );


        // --------------------------------------------------------------------
        // C reaches A.
        // --------------------------------------------------------------------

        if (testC.inside)
        {
            result.found  = 1;
            result.center = C.center;
            result.power  = C.power;

            return result;
        }
        else
        {
            // =================================================================
            // C did not confirm.
            //
            // Did testing C discover D1?
            // =================================================================

            if (testC.D1.valid)
            {
                Candidate D1 =
                    testC.D1;


                // Conceptually:
                //
                // DA = A - D1
                //
                // D1.discoveredFrom is automatically the point
                // where D1 was found.

                float3 D1A =
                    A - D1.center;


                CandidateTest testD1 =
                    TestCandidate(
                        A,
                        D1
                    );


                // -------------------------------------------------------------
                // D1 reaches A.
                // -------------------------------------------------------------

                if (testD1.inside)
                {
                    result.found  = 1;
                    result.center = D1.center;
                    result.power  = D1.power;

                    return result;
                }
            }


            // =================================================================
            // D1 didn't confirm or didn't exist.
            //
            // Test D2 if C discovered a second different candidate.
            // =================================================================

            if (testC.D2.valid)
            {
                Candidate D2 =
                    testC.D2;


                float3 D2A =
                    A - D2.center;


                CandidateTest testD2 =
                    TestCandidate(
                        A,
                        D2
                    );


                // -------------------------------------------------------------
                // D2 reaches A.
                // -------------------------------------------------------------

                if (testD2.inside)
                {
                    result.found  = 1;
                    result.center = D2.center;
                    result.power  = D2.power;

                    return result;
                }
            }


            // =================================================================
            // C, D1 and D2 all failed.
            // =================================================================

            result.found = 0;

            return result;
        }
    }
}
















A = worldPos
↓
B = (A.xy, 0)
↓
sampleB = SamplePoint(B)

IF sampleB is empty
    RETURN NONE

ELSE
    C = B + sampleB.xy
    C.power = sampleB.z

    TEST C
        R = distance(C, A)
        Dir = normalize(B - C)

        P1 = C + Dir * R
        sample P1

        IF P1 == C
            RETURN C

        ELSE IF P1 is empty
            C is OUT

        ELSE
            D1 = P1 + sampleP1.xy

            P2 = C - Dir * R
            sample P2

            IF P2 == C
                RETURN C

            ELSE IF P2 is empty
                C is OUT
                keep D1

            ELSE IF P2 == D1
                C is OUT
                keep D1

            ELSE
                D2 = P2 + sampleP2.xy
                C is OUT
                keep D1 + D2


    IF D1 exists
        TEST D1 with exactly the same function
        IF inside
            RETURN D1

    IF D2 exists
        TEST D2 with exactly the same function
        IF inside
            RETURN D2

RETURN NONE
