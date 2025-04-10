Here is a code snippet on how to do RayCasting with Lua:
```
function ray_caster:OnTick(deltaTime, timePoint)
    local worldTM = TransformBus.Event.GetWorldTM(self._raySourceEntityId)
    local direction = worldTM:GetBasisY()
    local start = worldTM:GetTranslation()
    local collisionGroup = ""
    local ignoreEntity = EntityId()
    local resultTuple = ScriptCanvasPhysics_WorldFunctions_RayCastWorldSpaceWithGroup(start, direction, self._maxRayCastDistance, collisionGroup, ignoreEntity)

    -- See Result tuple definition in:
    -- C:\GIT\o3de\Gems\ScriptCanvasPhysics\Code\Source\World.h
    local isHit = resultTuple:Get0()
    if not isHit then
        return
    end
    local hitWorldPos = resultTuple:Get1()
    local hitSurfaceNormal = resultTuple:Get2()
    local hitDistance = resultTuple:Get3()
    local hitEntityId = resultTuple:Get4()
    local hitMaterialCrc32 = resultTuple:Get5()

    -- Do something ...
end
```