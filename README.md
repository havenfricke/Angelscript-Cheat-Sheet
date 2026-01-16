# Unreal Engine → AngelScript Deep Cheat Sheet  
### Hazelight UnrealEngine-AngelScript Fork

This GPT generated document maps **core Unreal Engine gameplay, systems, and engine-level tasks** to their **AngelScript equivalents**.

It is intended as:
- a learning reference  
- a day-to-day lookup  
- a “what can I access from script?” guide  

AngelScript in Unreal (Hazelight fork):
- mirrors Blueprint/C++ APIs  
- overrides Blueprint events (`BlueprintOverride`)  
- exposes `UPROPERTY` / `UFUNCTION` / replication  
- runs at runtime (no C++ rebuild)

> **Important note about syntax:**  
> API availability and exact function names can vary slightly by engine version/fork.  
> Treat snippets as **patterns** that match Unreal’s Blueprint/C++ mental model.

---

## CORE RULES

- Scripts live under `ProjectRoot/Script/`  
- Classes must be valid Unreal classes (`AActor`, `UActorComponent`, etc.)  
- Lifecycle is accessed via `UFUNCTION(BlueprintOverride)`  
- If it appears in **Place Actors**, it’s valid  
- Unreal Editor runtime/logs are the source of truth

---

## 1. ACTORS

### 1.1 Create a placeable Actor
~~~cpp
class AMyActor : AActor
{
    UFUNCTION(BlueprintOverride)
    void BeginPlay()
    {
        Print("Actor started");
    }
}
~~~

### 1.2 Lifecycle overrides
~~~cpp
UFUNCTION(BlueprintOverride)
void BeginPlay() {}

UFUNCTION(BlueprintOverride)
void Tick(float DeltaSeconds) {}

UFUNCTION(BlueprintOverride)
void EndPlay(EEndPlayReason Reason) {}
~~~

### 1.3 Enable Tick
~~~cpp
default PrimaryActorTick.bCanEverTick = true;
~~~

### 1.4 Transform get/set
~~~cpp
FVector Location = GetActorLocation();
FRotator Rotation = GetActorRotation();
FVector Scale = GetActorScale3D();

SetActorLocation(Location + FVector(100, 0, 0));
SetActorRotation(Rotation);
SetActorScale3D(Scale);
~~~

### 1.5 Attach / detach actors
~~~cpp
AttachToActor(ParentActor, FAttachmentTransformRules::KeepWorldTransform);
DetachFromActor(FDetachmentTransformRules::KeepWorldTransform);
~~~

### 1.6 Destroy actor
~~~cpp
DestroyActor();
~~~

### 1.7 Tags
~~~cpp
Tags.Add(n"Enemy");
bool bHas = ActorHasTag(n"Enemy");
~~~

### 1.8 Find actors of class
~~~cpp
TArray<AActor> OutActors;
UGameplayStatics::GetAllActorsOfClass(this, SomeClass, OutActors);
~~~

---

## 2. PROPERTIES & REFLECTION

### 2.1 Expose variables to editor
~~~cpp
UPROPERTY(EditAnywhere)
float Speed = 600.0;
~~~

### 2.2 Read-only variables
~~~cpp
UPROPERTY(VisibleAnywhere)
int Health = 100;
~~~

### 2.3 Category grouping
~~~cpp
UPROPERTY(EditAnywhere, Category="Movement")
float JumpHeight = 420.0;
~~~

### 2.4 Default values (class defaults)
~~~cpp
default bReplicates = true;
default NetUpdateFrequency = 30.0;
~~~

### 2.5 BlueprintCallable functions
~~~cpp
UFUNCTION(BlueprintCallable)
void Heal(int Amount)
{
    Health += Amount;
}
~~~

---

## 3. COMPONENTS

### 3.1 Simple Actor Component
~~~cpp
class UHealthComponent : UActorComponent
{
    UPROPERTY(EditAnywhere)
    int MaxHealth = 100;

    int CurrentHealth = 0;

    UFUNCTION(BlueprintOverride)
    void BeginPlay()
    {
        CurrentHealth = MaxHealth;
    }
}
~~~

### 3.2 Tick in component
~~~cpp
default PrimaryComponentTick.bCanEverTick = true;

UFUNCTION(BlueprintOverride)
void TickComponent(float DeltaSeconds)
{
}
~~~

### 3.3 Access owner
~~~cpp
AActor Owner = GetOwner();
~~~

### 3.4 Find component by class
~~~cpp
auto Mesh = Cast<UStaticMeshComponent>(GetComponentByClass(UStaticMeshComponent::StaticClass()));
~~~

---

## 4. PAWNS & CHARACTERS

### 4.1 Pawn basics
~~~cpp
class AMyPawn : APawn
{
    UFUNCTION(BlueprintOverride)
    void BeginPlay() {}
}
~~~

### 4.2 Character movement input
~~~cpp
ACharacter Character = Cast<ACharacter>(this);
Character.AddMovementInput(GetActorForwardVector(), 1.0f);
~~~

### 4.3 Jump / crouch
~~~cpp
Character.Jump();
Character.StopJumping();
Character.Crouch();
Character.UnCrouch();
~~~

### 4.4 CharacterMovement settings
~~~cpp
UCharacterMovementComponent MoveComp = Character.GetCharacterMovement();
MoveComp.MaxWalkSpeed = 600.0;
MoveComp.JumpZVelocity = 420.0;
~~~

---

## 5. PLAYER CONTROLLER

### 5.1 Get player controller
~~~cpp
APlayerController PC = GetWorld().GetFirstPlayerController();
~~~

### 5.2 Possess pawn
~~~cpp
PC.Possess(MyPawn);
~~~

### 5.3 Mouse cursor
~~~cpp
PC.bShowMouseCursor = true;
~~~

### 5.4 Set input mode (pattern)
~~~cpp
// Pattern: PC.SetInputModeGameOnly(), PC.SetInputModeUIOnly(), or PC.SetInputModeGameAndUI()
~~~

---

## 6. INPUT (CONCEPTUAL)

> Input binding is project-specific (Enhanced Input recommended).  
> The handler functions themselves look like normal functions.

### 6.1 Example axis handler
~~~cpp
UFUNCTION()
void MoveForward(float Value)
{
    if (Value != 0.0f)
        AddMovementInput(GetActorForwardVector(), Value);
}
~~~

### 6.2 Example action handler
~~~cpp
UFUNCTION()
void OnJumpPressed()
{
    ACharacter C = Cast<ACharacter>(this);
    if (C !is null)
        C.Jump();
}
~~~

---

## 7. WORLD & GAME FLOW

### 7.1 Access world
~~~cpp
UWorld World = GetWorld();
~~~

### 7.2 Get game mode (server)
~~~cpp
AGameModeBase GM = World.GetAuthGameMode();
~~~

### 7.3 Get game state (all)
~~~cpp
AGameStateBase GS = World.GetGameState();
~~~

### 7.4 Level name
~~~cpp
string LevelName = World.GetMapName();
~~~

### 7.5 Open level
~~~cpp
UGameplayStatics::OpenLevel(this, n"NewMap");
~~~

---

## 8. SPAWNING

### 8.1 Spawn actor
~~~cpp
FTransform SpawnTransform;
SpawnTransform.SetLocation(GetActorLocation() + FVector(200,0,0));

AActor NewActor = SpawnActor(ActorClass, SpawnTransform);
~~~

### 8.2 Spawn deferred (pattern)
~~~cpp
AActor A = BeginDeferredActorSpawnFromClass(this, ActorClass, Transform);
FinishSpawningActor(A, Transform);
~~~

---

## 9. TIMERS

### 9.1 Delay execution
~~~cpp
FTimerHandle Timer;

GetWorld().GetTimerManager().SetTimer(
    Timer,
    this,
    n"OnTimer",
    2.0f,
    false
);

UFUNCTION()
void OnTimer()
{
    Print("Timer fired");
}
~~~

### 9.2 Clear timer
~~~cpp
GetWorld().GetTimerManager().ClearTimer(Timer);
~~~

---

## 10. COLLISION & TRACES

### 10.1 Line trace (pattern)
~~~cpp
FHitResult Hit;

bool bHit = System::LineTraceSingle(
    Start,
    End,
    ETraceTypeQuery::TraceTypeQuery1,
    false,
    Hit
);

if (bHit && Hit.Actor !is null)
{
    Print(Hit.Actor.GetName());
}
~~~

### 10.2 Sweep (pattern)
~~~cpp
System::SweepSingle(
    Start,
    End,
    Rotation,
    Shape,
    ETraceTypeQuery::TraceTypeQuery1,
    false,
    Hit
);
~~~

### 10.3 Overlap handler (pattern)
~~~cpp
UFUNCTION()
void OnOverlap(
    UPrimitiveComponent Overlapped,
    AActor Other,
    UPrimitiveComponent OtherComp,
    int BodyIndex,
    bool bFromSweep,
    FHitResult Sweep
)
{
}
~~~

---

## 11. DAMAGE

### 11.1 Apply damage
~~~cpp
UGameplayStatics::ApplyDamage(
    TargetActor,
    DamageAmount,
    InstigatorController,
    this,
    DamageTypeClass
);
~~~

### 11.2 Receive damage (pattern)
~~~cpp
UFUNCTION()
void ReceiveAnyDamage(
    float Damage,
    UDamageType DamageType,
    AController Instigator,
    AActor DamageCauser
)
{
}
~~~

---

## 12. NETWORKING

### 12.1 Enable replication
~~~cpp
default bReplicates = true;
~~~

### 12.2 Replicated property
~~~cpp
UPROPERTY(Replicated)
int Health;
~~~

### 12.3 RepNotify (pattern)
~~~cpp
UPROPERTY(ReplicatedUsing=OnRep_Health)
int Health;

UFUNCTION()
void OnRep_Health()
{
}
~~~

### 12.4 RPCs (pattern)
~~~cpp
UFUNCTION(Server)
void Server_DoAction();

UFUNCTION(Client)
void Client_Notify();

UFUNCTION(NetMulticast)
void Multicast_Explode();
~~~

---

## 13. UI (UMG)

### 13.1 Create widget (pattern)
~~~cpp
UUserWidget Widget = CreateWidget(PC, WidgetClass);
Widget.AddToViewport();
~~~

### 13.2 Remove widget
~~~cpp
Widget.RemoveFromParent();
~~~

---

## 14. DEBUGGING

### 14.1 Print
~~~cpp
Print("Message");
~~~

### 14.2 Actor-scoped debug
~~~cpp
Print("[" + GetName() + "] Debug");
~~~

---

## 15. SMOKE TEST (KEEP FOREVER)

~~~cpp
class ASmokeTestActor : AActor
{
    UFUNCTION(BlueprintOverride)
    void BeginPlay()
    {
        Print("AngelScript OK");
    }
}
~~~

If this fails, the pipeline is broken — not your gameplay code.

---

## 16. DAILY LEARNING LOOP

1. Pick one Unreal task  
2. Write the smallest possible `.as` script  
3. Save file  
4. Place Actor  
5. Play  
6. Observe  
7. Extend  

AngelScript rewards small, isolated experiments.
