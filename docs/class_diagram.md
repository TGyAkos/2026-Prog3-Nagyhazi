```mermaid
classDiagram
direction BT
class AlternativeOnlyDialog {
  - Recipe selectedRecipe
  - buildUi(Catalog, Item, IconCacheService) void
  - escapeHtml(String) String
  - formatAmounts(Catalog, List~ItemAmount~) String
   Recipe selectedRecipe
}
class AlternativeRecipeAndAutoTest {
  ~ autoModeMaximizesOutputAcrossAlternativeRecipes() void
  ~ defaultModeWarnsAndAllowsAbortOrContinueWhenOnlyAlternativeExists() void
  ~ defaultModePromptsWhenMultipleOriginalRecipesExist() void
}
class AutoOptimizer {
  - evaluateLeafAssignment(Catalog, ProductionPlanConfig, UUID, Map~UUID, Double~, Map~UUID, Double~, Map~UUID, Recipe~, Set~UUID~, SearchState) void
  - dfs(Catalog, ProductionPlanConfig, UUID, Map~UUID, Double~, Map~UUID, Double~, Map~UUID, List~Recipe~~, List~UUID~, int, Map~UUID, Recipe~, Set~UUID~, SearchState) void
  - generateRecyclingCandidates(ProductionPlanConfig, Set~UUID~) List~Map~UUID, Boolean~~
  + optimize(Catalog, ProductionPlanConfig) ProductionPlanResult
  - computeCraftableItems(Catalog, Set~UUID~) Set~UUID~
}
class ByproductAnalysisResult {
  - Map~UUID, Boolean~ effectiveRecycling
  - Set~UUID~ recyclableByproductIds
  - Map~UUID, Double~ byproductOutputSurplus
  - Map~UUID, Double~ netExternalInputRequired
  - List~SolverNotice~ notices
   List~SolverNotice~ notices
   Map~UUID, Boolean~ effectiveRecycling
   Set~UUID~ recyclableByproductIds
   Map~UUID, Double~ byproductOutputSurplus
   Map~UUID, Double~ netExternalInputRequired
}
class ByproductAnalyzer {
  + analyze(Catalog, List~Recipe~, Map~UUID, Double~, Set~UUID~, Map~UUID, Double~, Map~UUID, Boolean~) ByproductAnalysisResult
  - cycleHasExternalOrBaseInput(UUID, List~Recipe~, Map~UUID, Double~, Map~UUID, Double~, Map~UUID, Boolean~) boolean
  + findRecyclableByproducts(List~Recipe~) Set~UUID~
}
class CalculationMode {
<<enumeration>>
  - String displayName
  + toString() String
  + valueOf(String) CalculationMode
  + values() CalculationMode[]
   String displayName
}
class Catalog {
  - String name
  + findMachine(UUID) Optional~Machine~
  + addAllItems(Collection~Item~) void
  + addAllRecipes(Collection~Recipe~) void
  + findItem(UUID) Optional~Item~
  + getRecipesProducing(UUID) List~Recipe~
  + putItem(Item) void
  + removeRecipe(UUID) void
  + findRecipe(UUID) Optional~Recipe~
  + removeItem(UUID) void
  + putRecipe(Recipe) void
  + getCompatibleMachines(Recipe) List~Machine~
  + clear() void
   List~Item~ plainItems
   String name
   List~Item~ allItems
   List~Recipe~ recipes
   Set~String~ machineTypes
   List~Machine~ machines
}
class CatalogAdapter {
  + serialize(Catalog, Type, JsonSerializationContext) JsonElement
  + deserialize(JsonElement, Type, JsonDeserializationContext) Catalog
}
class CatalogRepository {
  + load(Path) Catalog
  + loadDefaultPreset() Catalog
  + loadFromResource(String) Catalog
  + save(Catalog, Path) void
}
class CatalogService {
  - Catalog catalog
  + updateRecipe(UUID, String, double, String, boolean, List~RecipeMachineSpec~, List~ItemAmount~, List~ItemAmount~, List~ItemAmount~) void
  + deleteItem(UUID) void
  + validateRecipe(Recipe) void
  - validateItemFields(String) void
  - findRecipesLeftWithoutMachinesIfRemoved(Machine) List~String~
  - validateMachineFields(String, String, double) void
  + updateMachine(UUID, String, String, String, double) void
  + createRecipe(String, double, String, boolean, List~RecipeMachineSpec~, List~ItemAmount~, List~ItemAmount~, List~ItemAmount~) Recipe
  - findRecipesReferencingItem(UUID) List~String~
  + deleteMachine(UUID) void
  + createMachine(String, String, String, double) Machine
  + createItem(String, String) Item
  + updateItem(UUID, String, String) void
  - validateItemAmounts(List~ItemAmount~, String, boolean) void
  - applyDefaultRecipeImage(Recipe) void
  + deleteRecipe(UUID) void
   Catalog catalog
}
class CatalogServiceTest {
  ~ blocksMachineDeletionWhenExplicitlyReferencedOrLastForType() void
  ~ blocksItemDeletionWhenReferencedByRecipe() void
  ~ machineCanBeCraftedAsRecipeOutputAndCannotBeDeletedWhileReferenced() void
}
class DependencyTreeModel {
  + build(Catalog, ProductionPlanResult, TimeUnit) DefaultTreeModel
  - buildRecipeBranch(Catalog, ProductionPlanResult, Map~UUID, ProductionNode~, Set~UUID~, Set~UUID~, ProductionNode, double, TimeUnit, Set~UUID~) DefaultMutableTreeNode
  + formatRate(double, TimeUnit) String
}
class EdgeType {
<<enumeration>>
  - String label
  + toString() String
  + values() EdgeType[]
  + valueOf(String) EdgeType
   String label
}
class EdgesTableModel {
  - TimeUnit displayUnit
  + setData(ProductionPlanResult, TimeUnit) void
  + getColumnName(int) String
  + getValueAt(int, int) Object
   int rowCount
   TimeUnit displayUnit
   int columnCount
}
class ErrorDialogHelper {
  + showInfo(Component, String, String) void
  + showWarning(Component, String, String) void
  - wrapMessage(String) String
  + confirm(Component, String, String) boolean
  + showError(Component, String, String) void
}
class FlowEdge {
  - UUID targetRecipeId
  - String itemName
  - String targetLabel
  - UUID itemId
  - UUID sourceRecipeId
  - double ratePerSecond
  - String sourceLabel
  - EdgeType type
   String itemName
   String sourceLabel
   String targetLabel
   UUID targetRecipeId
   UUID itemId
   double ratePerSecond
   UUID sourceRecipeId
   EdgeType type
   boolean recursive
}
class GsonFactory {
  + createGson() Gson
}
class IconCacheService {
  - createPlaceholder(int) ImageIcon
  + getIcon(String, Runnable) Icon
  + getIcon(String, int, Runnable) Icon
  - loadAndScale(String, int) ImageIcon
  + shutdown() void
}
class InputSummaryEntry {
  - String itemName
  - Double suppliedCapPerSecond
  - boolean bottleneck
  - double requiredRatePerSecond
  - UUID itemId
   String itemName
   Double suppliedCapPerSecond
   boolean bottleneck
   double requiredRatePerSecond
   UUID itemId
}
class InstantAdapter {
  + deserialize(JsonElement, Type, JsonDeserializationContext) Instant
  + serialize(Instant, Type, JsonSerializationContext) JsonElement
}
class Item {
  - UUID id
  - String img
  - String name
  + toString() String
  + hashCode() int
  + equals(Object) boolean
   String name
   String img
   UUID id
}
class ItemAmount {
  - UUID id
  - double piece
  + equals(Object) boolean
  + hashCode() int
   UUID id
   double piece
}
class ItemAmountRow
class ItemAmountTableModel {
  + setValueAt(Object, int, int) void
  + getValueAt(int, int) Object
  + getColumnClass(int) Class~?~
  + getColumnName(int) String
  + isCellEditable(int, int) boolean
   int rowCount
   int columnCount
}
class ItemComboBoxRenderer {
  + getListCellRendererComponent(JList~?~, Object, int, boolean, boolean) Component
}
class ItemEditDialog {
  - boolean confirmed
  - updatePreview() void
  - chooseFile() void
  - onSave() void
  - buildUi() void
   String itemName
   String itemImg
   boolean confirmed
}
class ItemManagerPanel {
  - buildUi() void
  - applyFilter() void
  - onAdd() void
  - onEdit() void
  + refresh() void
  - onDelete() void
   Item selectedItem
}
class ItemTableCellRenderer {
  + getTableCellRendererComponent(JTable, Object, boolean, boolean, int, int) Component
}
class ItemTableModel {
  + getColumnName(int) String
  + getColumnClass(int) Class~?~
  + getValueAt(int, int) Object
   int rowCount
   int columnCount
}
class Level {
<<enumeration>>
  + values() Level[]
  + valueOf(String) Level
}
class LinearSystemSolver {
  + solve(double[][], double[]) double[]
}
class Machine {
  - double multiplier
  - String type
   double multiplier
   String type
}
class MachineComboBoxEditor {
  + getTableCellEditorComponent(JTable, Object, boolean, int, int) Component
}
class MachineEditDialog {
  - boolean confirmed
  - chooseFile() void
  - buildUi() void
  - updatePreview() void
  - onSave() void
   double multiplier
   String machineImg
   boolean confirmed
   String machineName
   String machineType
}
class MachineManagerPanel {
  - onEdit() void
  - onDelete() void
  - buildUi() void
  + refresh() void
  - applyFilter() void
  - onAdd() void
   Machine selectedMachine
}
class MachineSpecRow
class MachineSpecTableModel {
  + getColumnClass(int) Class~?~
  + getValueAt(int, int) Object
  + isCellEditable(int, int) boolean
  + setValueAt(Object, int, int) void
  + getColumnName(int) String
   int rowCount
   int columnCount
}
class MachineTableModel {
  + getColumnName(int) String
  + getValueAt(int, int) Object
  + getColumnClass(int) Class~?~
   int rowCount
   int columnCount
}
class MachineTargetCellEditor {
  + getTableCellEditorComponent(JTable, Object, boolean, int, int) Component
}
class MachineTotal {
  - UUID machineId
  - int ceilCountSum
  - String machineName
  - double exactCount
   UUID machineId
   String machineName
   int ceilCountSum
   double exactCount
}
class MachineTotalsModel {
  + getValueAt(int, int) Object
  + getColumnName(int) String
   int rowCount
   List~MachineTotal~ data
   int columnCount
}
class Main {
  + main(String[]) void
}
class MainFrame {
  - confirmDiscardChanges() boolean
  - saveCatalog(boolean) void
  - newCatalog() void
  - openCatalog() void
  - updateStatusBar() void
  - createMenuBar() JMenuBar
  - replaceCatalog(Catalog, Path, boolean) void
  - buildUi() void
  - exitApplication() void
  - onCatalogModified() void
  - loadDefaultCatalog() void
}
class MaxOutputSolverTest {
  ~ identifiesBottleneckAmongMultipleUserInputs() void
  ~ computesMaxOutputWithBottleneckAndCalculatesMissingRequiredInputs() void
  ~ throwsErrorWhenNoneOfTheUserInputsAreUsed() void
}
class MultiplierCalculationTest {
  ~ specificMachineIdOverridesGenericTypeMultiplier() void
  ~ timeUnitAndCeilMachineCountHandleEpsilonCleanly() void
}
class OverrideRow
class OverrideTableModel {
  + getColumnClass(int) Class~?~
  + isCellEditable(int, int) boolean
  + getValueAt(int, int) Object
  + setValueAt(Object, int, int) void
  + getColumnName(int) String
   int rowCount
   int columnCount
}
class PersistenceRoundTripTest {
  ~ catalogPresetAndSaveLoadRoundTrip() void
  ~ savedPlanRoundTripAndCatalogValidation() void
}
class PlanConfigPanel {
  - JComboBox~Item~ singleTargetCombo
  - Map~UUID, UUID~ machineSelections
  - JTable inputsTable
  - Map~UUID, Boolean~ recycledByproducts
  - JTable targetsTable
  + refreshCatalog(Catalog) void
  + stopEditing() void
  + resetSelections() void
  - buildUi() void
  + openOverrideDialog(UUID) void
  + buildConfig() ProductionPlanConfig
  - onAddTarget() void
  - onModeChanged() void
  + setBusy(boolean, Runnable) void
  - pickNextItem(List~Item~, RateTableModel) Item
  - updateOverridesSummary() void
  - onAddInput() void
  + loadConfig(ProductionPlanConfig) void
  - removeSelectedRow(JTable, RateTableModel) void
   Map~UUID, UUID~ machineSelections
   JTable inputsTable
   TimeUnit displayUnit
   Map~UUID, Boolean~ recycledByproducts
   JComboBox~Item~ singleTargetCombo
   JTable targetsTable
}
class PlanRepository {
  + save(SavedPlan, Path) void
  + validateAgainstCatalog(SavedPlan, Catalog) List~String~
  + load(Path) SavedPlan
}
class PlanResultPanel {
  - TimeUnit displayUnit
  - refreshViews() void
  - wrapSummaryTable(String, JTable) JPanel
  - onChangeSelectedStepRecipe() void
  - collapseAllTreeNodes() void
  - expandAllTreeNodes() void
  + setResult(Catalog, ProductionPlanResult, TimeUnit) void
  + clear() void
  - buildUi() void
   TimeUnit displayUnit
}
class PlannerPanel {
  - PlanResultPanel resultPanel
  - PlanConfigPanel configPanel
  - ProductionPlanResult lastSolvedResult
  + savePlan() void
  - recalculateSilently(Catalog) void
  - runAutoInBackground(Catalog, ProductionPlanConfig, boolean) void
  - openRecipeOverrideForItem(UUID) void
  + refreshCatalog() void
  - onDisplayUnitChanged(TimeUnit) void
  - buildUi() void
  + clearResults() void
  + calculate() void
  + loadPlan() void
   ProductionPlanResult lastSolvedResult
   PlanResultPanel resultPanel
   PlanConfigPanel configPanel
}
class PlannerRefreshTest {
  ~ newItemsMachinesAndRecipesUpdateSelectorsAndRecalculatePlan() void
  ~ rateCellEditorAcceptsBlankWhenAllowedAndRejectsInvalidRates() void
  - editorComboContainsItem(JTable, UUID) boolean
  - comboContainsItem(ComboBoxModel~?~, UUID) boolean
  ~ singleTargetSelectionAndReloadedItemReferencesArePreservedAcrossRefresh() void
}
class ProductionNode {
  - boolean originalRecipe
  - UUID machineId
  - String machineName
  - int ceilMachineCount
  - List~RateEntry~ inputs
  - List~RateEntry~ outputs
  - String recipeName
  - List~RateEntry~ byproducts
  - double executionsPerSecond
  - UUID recipeId
  - double effectiveTimeSeconds
  - double exactMachineCount
  + computeCeilMachines(double) int
   String recipeName
   int ceilMachineCount
   double effectiveTimeSeconds
   boolean originalRecipe
   UUID recipeId
   List~RateEntry~ byproducts
   double executionsPerSecond
   UUID machineId
   String machineName
   List~RateEntry~ inputs
   double exactMachineCount
   List~RateEntry~ outputs
}
class ProductionPlanConfig {
  - TimeUnit displayUnit
  - Map~UUID, UUID~ recipeOverrides
  - boolean autoMode
  - Map~UUID, UUID~ machineSelections
  - CalculationMode mode
  - Map~UUID, Boolean~ recycledByproducts
  - List~RateEntry~ inputs
  - List~RateEntry~ targets
   List~RateEntry~ targets
   Map~UUID, UUID~ machineSelections
   boolean autoMode
   TimeUnit displayUnit
   List~RateEntry~ inputs
   Map~UUID, Boolean~ recycledByproducts
   Map~UUID, UUID~ recipeOverrides
   CalculationMode mode
}
class ProductionPlanResult {
  - Map~UUID, UUID~ resolvedMachines
  - List~FlowEdge~ edges
  - List~SolverNotice~ notices
  - Map~UUID, Boolean~ resolvedRecycling
  - List~MachineTotal~ machineTotals
  - List~RateEntry~ finalOutputs
  - Set~UUID~ recyclableByproductIds
  - Map~UUID, UUID~ resolvedRecipes
  - List~ProductionNode~ nodes
  - List~RateEntry~ calculatedMissingInputs
  - CalculationMode mode
  - List~InputSummaryEntry~ userInputs
  - List~RateEntry~ byproductOutputs
   List~InputSummaryEntry~ userInputs
   List~SolverNotice~ notices
   List~RateEntry~ calculatedMissingInputs
   Map~UUID, Boolean~ resolvedRecycling
   Map~UUID, UUID~ resolvedRecipes
   List~FlowEdge~ edges
   List~ProductionNode~ nodes
   CalculationMode mode
   List~RateEntry~ byproductOutputs
   Set~UUID~ recyclableByproductIds
   List~RateEntry~ finalOutputs
   Map~UUID, UUID~ resolvedMachines
   List~MachineTotal~ machineTotals
}
class ProductionSolver {
  ~ solveResolvedGraph(Catalog, ProductionPlanConfig, ResolvedGraph, Map~UUID, Double~, Map~UUID, Double~) ProductionPlanResult
  - resolveMachineForRecipe(Catalog, ProductionPlanConfig, Recipe) Machine
  ~ extractUserInputs(Catalog, ProductionPlanConfig) Map~UUID, Double~
  - validateConfig(Catalog, ProductionPlanConfig) void
  - solveForDemands(Catalog, ProductionPlanConfig, ResolvedGraph, Map~UUID, Double~, Map~UUID, Double~) ProductionPlanResult
  - buildResult(Catalog, ProductionPlanConfig, List~Recipe~, Map~UUID, Double~, Map~UUID, Recipe~, Map~UUID, Double~, Map~UUID, Double~, ByproductAnalysisResult) ProductionPlanResult
  - solveActiveSet(List~Recipe~, Map~UUID, UUID~, Map~UUID, Double~, Map~UUID, Boolean~, Set~UUID~) Map~UUID, Double~
  ~ extractTargets(Catalog, ProductionPlanConfig) Map~UUID, Double~
  + solve(Catalog, ProductionPlanConfig, RecipeResolutionCallback) ProductionPlanResult
  - buildFlowEdges(Catalog, ProductionPlanResult, ByproductAnalysisResult) void
  - computeNetProduction(UUID, List~Recipe~, Map~UUID, Double~, Map~UUID, Boolean~) double
}
class RateCellEditor {
  + stopCellEditing() boolean
  + getTableCellEditorComponent(JTable, Object, boolean, int, int) Component
   Object cellEditorValue
}
class RateEntry {
  - UUID itemId
  - TimeUnit unit
  - Double rate
  + hashCode() int
  + equals(Object) boolean
   TimeUnit unit
   Double rate
   Double ratePerSecond
   UUID itemId
}
class RateRow
class RateSummaryModel {
  ~ setData(Catalog, List~RateEntry~, List~RateEntry~, TimeUnit) void
  + getColumnName(int) String
  + getValueAt(int, int) Object
   int rowCount
   int columnCount
}
class RateTableModel {
  + getColumnClass(int) Class~?~
  + getValueAt(int, int) Object
  + isCellEditable(int, int) boolean
  + getColumnName(int) String
  + setValueAt(Object, int, int) void
   int rowCount
   int columnCount
}
class Recipe {
  - UUID id
  - String img
  - boolean isOriginal
  - List~RecipeMachineSpec~ machines
  - double time
  - List~ItemAmount~ inputs
  - List~ItemAmount~ outputs
  - String name
  - List~ItemAmount~ byproducts
  + isCompatibleWith(Machine) boolean
  + findRecipeMultiplierFor(Machine) OptionalDouble
  + consumesInput(UUID) boolean
  + equals(Object) boolean
  + producesByproduct(UUID) boolean
  + toString() String
  + getEffectiveTime(Machine) double
  + getInputPiece(UUID) double
  + getOutputPiece(UUID) double
  + hashCode() int
  + producesOutput(UUID) boolean
  + getByproductPiece(UUID) double
   String name
   String img
   List~ItemAmount~ byproducts
   List~RecipeMachineSpec~ machines
   UUID id
   List~ItemAmount~ inputs
   List~ItemAmount~ outputs
   boolean isOriginal
   double time
}
class RecipeCellEditor {
  + getTableCellEditorComponent(JTable, Object, boolean, int, int) Component
}
class RecipeConflictDialog {
  - Recipe selectedRecipe
  - buildUi(Catalog, Item, IconCacheService) void
  - escapeHtml(String) String
  - formatAmounts(Catalog, List~ItemAmount~) String
   Recipe selectedRecipe
}
class RecipeEditDialog {
  - boolean confirmed
  - chooseFile() void
  - updatePreview() void
  - createMachinesPanel() JPanel
  - createItemAmountPanel(ItemAmountTableModel) JPanel
  - onSave() void
  - buildUi() void
  - toItemAmounts(ItemAmountTableModel) List~ItemAmount~
  - updateTabTitles() void
  - stopAllEditors() void
   boolean confirmed
}
class RecipeMachineSpec {
  - String type
  - double multiplier
  - UUID id
  + byId(UUID, double) RecipeMachineSpec
  + byType(String, double) RecipeMachineSpec
  + hashCode() int
  + equals(Object) boolean
   double multiplier
   UUID id
   String type
   boolean specificMachine
   boolean machineType
}
class RecipeManagerPanel {
  - buildUi() void
  - applyFilter() void
  + refresh() void
  - formatAmounts(List~ItemAmount~) String
  - onAdd() void
  - formatQty(double) String
  - formatMachines(List~RecipeMachineSpec~) String
  - onEdit() void
  - onDelete() void
   Recipe selectedRecipe
}
class RecipeOption {
  + toString() String
}
class RecipeOverrideDialog {
  - boolean confirmed
  - buildUi(UUID) void
   Map~UUID, UUID~ overrides
   boolean confirmed
}
class RecipeResolutionCallback {
<<Interface>>
  + nonInteractiveFirst() RecipeResolutionCallback
  + chooseOriginalRecipe(Item, List~Recipe~) Recipe
  + confirmAlternativeRecipe(Item, List~Recipe~) Recipe
}
class RecipeResolver {
  + isEligibleTarget(Catalog, UUID) boolean
  + getEligibleTargetItems(Catalog) List~Item~
  + resolve(Catalog, CalculationMode, Set~UUID~, Set~UUID~, Map~UUID, UUID~, RecipeResolutionCallback) ResolvedGraph
}
class RecipeTableModel {
  + getColumnClass(int) Class~?~
  + getColumnName(int) String
  + getValueAt(int, int) Object
   int rowCount
   int columnCount
}
class RecursiveByproductTest {
  ~ surplusByproductWithOtherExternalInputEmitsSurplusAsByproductOutput() void
  ~ partialOffsetAndByproductOutputToggle() void
  ~ selfSustainingLoopProducesInfoNoticeAndZeroExternalInput() void
  ~ positiveFeedbackWithoutExternalInputThrowsError() void
}
class ResolvedGraph {
  - Set~Recipe~ activeRecipes
  - Set~UUID~ leafItemIds
  - Map~UUID, Recipe~ chosenRecipeByItem
   Map~UUID, Recipe~ chosenRecipeByItem
   Set~UUID~ leafItemIds
   Set~Recipe~ activeRecipes
}
class SavedPlan {
  - String planName
  - String catalogName
  - ProductionPlanResult result
  - Instant savedAt
  - ProductionPlanConfig config
   ProductionPlanResult result
   ProductionPlanConfig config
   String planName
   Instant savedAt
   String catalogName
}
class SearchState
class SolverException
class SolverNotice {
  - Level level
  - String message
  + toString() String
   Level level
   String message
}
class StepsTableModel {
  - TimeUnit displayUnit
  + getNodeAt(int) ProductionNode
  + setValueAt(Object, int, int) void
  + getColumnName(int) String
  + isCellEditable(int, int) boolean
  + setData(Catalog, ProductionPlanResult, TimeUnit) void
  + getColumnClass(int) Class~?~
  + getValueAt(int, int) Object
  - formatRates(List~RateEntry~) String
  + findFirstRecyclableByproduct(ProductionNode) UUID
   int rowCount
   TimeUnit displayUnit
   int columnCount
}
class TargetOutputSolverTest {
  ~ failsInTargetModeWhenLeafRawItemIsNotSupplied() void
  ~ rejectsIneligibleTargetsWithoutInputsOrRecipes() void
  ~ supportsMultipleTargetsAndCoProductRecipes() void
  ~ solvesMultiStepChainWithMachineSelectionAndInputlessRecipe() void
}
class TimeUnit {
<<enumeration>>
  - String label
  + toPerSecond(double) double
  + toString() String
  + values() TimeUnit[]
  + fromPerSecond(double) double
  + valueOf(String) TimeUnit
   String label
}
class TreeNodeData {
  - String iconPath
  - String label
  - boolean recursiveTag
  + toString() String
   boolean recursiveTag
   String iconPath
   String label
}
class UiModelsTest {
  ~ dependencyTreeStepsAndEdgesModelsPopulateAndConvertUnits() void
  ~ mainFrameInitializesCleanlyOnEdtWhenDisplayAvailable() void
}
class UserInputsSummaryModel {
  + getValueAt(int, int) Object
  ~ setData(List~InputSummaryEntry~, TimeUnit) void
  + getColumnName(int) String
   int rowCount
   int columnCount
}
class UuidAdapter {
  + deserialize(JsonElement, Type, JsonDeserializationContext) UUID
  + serialize(UUID, Type, JsonSerializationContext) JsonElement
}
class ValidationException

AlternativeOnlyDialog "1" *--> "alternatives *" Recipe 
AutoOptimizer "1" *--> "solver 1" ProductionSolver 
ByproductAnalyzer  -->  ByproductAnalysisResult 
ByproductAnalysisResult "1" *--> "notices *" SolverNotice 
Catalog "1" *--> "itemsById *" Item 
Catalog "1" *--> "recipesById *" Recipe 
GsonFactory  -->  CatalogAdapter 
CatalogService "1" *--> "catalog 1" Catalog 
FlowEdge  -->  EdgeType 
EdgesTableModel "1" *--> "edges *" FlowEdge 
EdgesTableModel "1" *--> "displayUnit 1" TimeUnit 
FlowEdge "1" *--> "type 1" EdgeType 
ProductionPlanResult  -->  InputSummaryEntry 
GsonFactory  -->  InstantAdapter 
ItemAmountRow "1" *--> "item 1" Item 
RecipeEditDialog  -->  ItemAmountRow 
ItemAmountTableModel "1" *--> "rows *" ItemAmountRow 
RecipeEditDialog  -->  ItemAmountTableModel 
ItemComboBoxRenderer "1" *--> "iconCache 1" IconCacheService 
ItemEditDialog "1" *--> "iconCache 1" IconCacheService 
ItemManagerPanel "1" *--> "catalogService 1" CatalogService 
ItemManagerPanel "1" *--> "iconCache 1" IconCacheService 
ItemManagerPanel "1" *--> "tableModel 1" ItemTableModel 
PlanConfigPanel  -->  ItemTableCellRenderer 
ItemTableModel "1" *--> "items *" Item 
ItemManagerPanel  -->  ItemTableModel 
SolverNotice  -->  Level 
Machine  -->  Item 
MachineEditDialog "1" *--> "iconCache 1" IconCacheService 
MachineManagerPanel "1" *--> "catalogService 1" CatalogService 
MachineManagerPanel "1" *--> "iconCache 1" IconCacheService 
MachineManagerPanel "1" *--> "tableModel 1" MachineTableModel 
RecipeEditDialog  -->  MachineSpecRow 
MachineSpecTableModel "1" *--> "rows *" MachineSpecRow 
RecipeEditDialog  -->  MachineSpecTableModel 
MachineTableModel "1" *--> "machines *" Machine 
MachineManagerPanel  -->  MachineTableModel 
RecipeEditDialog  -->  MachineTargetCellEditor 
ProductionPlanResult  -->  MachineTotal 
MachineTotalsModel "1" *--> "rows *" MachineTotal 
PlanResultPanel  -->  MachineTotalsModel 
MainFrame "1" *--> "catalogRepository 1" CatalogRepository 
MainFrame "1" *--> "catalogService 1" CatalogService 
MainFrame "1" *--> "iconCache 1" IconCacheService 
MainFrame "1" *--> "itemManagerPanel 1" ItemManagerPanel 
MainFrame "1" *--> "machineManagerPanel 1" MachineManagerPanel 
MainFrame "1" *--> "plannerPanel 1" PlannerPanel 
MainFrame "1" *--> "recipeManagerPanel 1" RecipeManagerPanel 
OverrideRow "1" *--> "item 1" Item 
OverrideRow "1" *--> "recipes *" Recipe 
RecipeOverrideDialog  -->  OverrideRow 
OverrideTableModel "1" *--> "rows *" OverrideRow 
RecipeOverrideDialog  -->  OverrideTableModel 
PlanConfigPanel "1" *--> "catalog 1" Catalog 
PlanConfigPanel "1" *--> "iconCache 1" IconCacheService 
PlanConfigPanel "1" *--> "targetsModel 1" RateTableModel 
PlanResultPanel "1" *--> "catalog 1" Catalog 
PlanResultPanel "1" *--> "edgesModel 1" EdgesTableModel 
PlanResultPanel "1" *--> "iconCache 1" IconCacheService 
PlanResultPanel "1" *--> "machineTotalsModel 1" MachineTotalsModel 
PlanResultPanel "1" *--> "currentResult 1" ProductionPlanResult 
PlanResultPanel "1" *--> "missingInputsModel 1" RateSummaryModel 
PlanResultPanel "1" *--> "stepsModel 1" StepsTableModel 
PlanResultPanel "1" *--> "displayUnit 1" TimeUnit 
PlanResultPanel "1" *--> "userInputsModel 1" UserInputsSummaryModel 
PlannerPanel "1" *--> "catalogService 1" CatalogService 
PlannerPanel "1" *--> "iconCache 1" IconCacheService 
PlannerPanel "1" *--> "configPanel 1" PlanConfigPanel 
PlannerPanel "1" *--> "planRepository 1" PlanRepository 
PlannerPanel "1" *--> "resultPanel 1" PlanResultPanel 
PlannerPanel "1" *--> "lastSolvedConfig 1" ProductionPlanConfig 
PlannerPanel "1" *--> "lastSolvedResult 1" ProductionPlanResult 
PlannerPanel "1" *--> "solver 1" ProductionSolver 
ProductionNode "1" *--> "inputs *" RateEntry 
ProductionPlanConfig "1" *--> "mode 1" CalculationMode 
ProductionPlanConfig "1" *--> "inputs *" RateEntry 
ProductionPlanConfig "1" *--> "displayUnit 1" TimeUnit 
ProductionPlanResult "1" *--> "mode 1" CalculationMode 
ProductionPlanResult "1" *--> "edges *" FlowEdge 
ProductionPlanResult "1" *--> "userInputs *" InputSummaryEntry 
ProductionPlanResult "1" *--> "machineTotals *" MachineTotal 
ProductionPlanResult "1" *--> "nodes *" ProductionNode 
ProductionPlanResult "1" *--> "calculatedMissingInputs *" RateEntry 
ProductionPlanResult "1" *--> "notices *" SolverNotice 
ProductionSolver "1" *--> "autoOptimizer 1" AutoOptimizer 
ProductionSolver "1" *--> "byproductAnalyzer 1" ByproductAnalyzer 
ProductionSolver "1" *--> "recipeResolver 1" RecipeResolver 
PlanConfigPanel  -->  RateCellEditor 
RateEntry "1" *--> "unit 1" TimeUnit 
RateRow "1" *--> "item 1" Item 
PlanConfigPanel  -->  RateRow 
RateRow "1" *--> "unit 1" TimeUnit 
PlanResultPanel  -->  RateSummaryModel 
PlanConfigPanel  -->  RateTableModel 
RateTableModel "1" *--> "rows *" RateRow 
Recipe "1" *--> "inputs *" ItemAmount 
Recipe "1" *--> "machines *" RecipeMachineSpec 
RecipeOverrideDialog  -->  RecipeCellEditor 
RecipeConflictDialog "1" *--> "candidates *" Recipe 
RecipeEditDialog "1" *--> "catalog 1" Catalog 
RecipeEditDialog "1" *--> "catalogService 1" CatalogService 
RecipeEditDialog "1" *--> "iconCache 1" IconCacheService 
RecipeEditDialog "1" *--> "inputsModel 1" ItemAmountTableModel 
RecipeEditDialog "1" *--> "machineModel 1" MachineSpecTableModel 
RecipeEditDialog "1" *--> "existing 1" Recipe 
RecipeManagerPanel "1" *--> "catalogService 1" CatalogService 
RecipeManagerPanel "1" *--> "iconCache 1" IconCacheService 
RecipeManagerPanel "1" *--> "tableModel 1" RecipeTableModel 
RecipeOption "1" *--> "recipe 1" Recipe 
RecipeOverrideDialog  -->  RecipeOption 
RecipeOverrideDialog "1" *--> "catalog 1" Catalog 
RecipeOverrideDialog "1" *--> "iconCache 1" IconCacheService 
RecipeOverrideDialog "1" *--> "tableModel 1" OverrideTableModel 
RecipeTableModel "1" *--> "recipes *" Recipe 
RecipeManagerPanel  -->  RecipeTableModel 
ResolvedGraph "1" *--> "chosenRecipeByItem *" Recipe 
RecipeResolver  -->  ResolvedGraph 
SavedPlan "1" *--> "config 1" ProductionPlanConfig 
SavedPlan "1" *--> "result 1" ProductionPlanResult 
AutoOptimizer  -->  SearchState 
SearchState "1" *--> "bestResult 1" ProductionPlanResult 
SolverNotice "1" *--> "level 1" Level 
StepsTableModel "1" *--> "catalog 1" Catalog 
StepsTableModel "1" *--> "nodes *" ProductionNode 
StepsTableModel "1" *--> "result 1" ProductionPlanResult 
StepsTableModel "1" *--> "displayUnit 1" TimeUnit 
DependencyTreeModel  -->  TreeNodeData 
UserInputsSummaryModel "1" *--> "rows *" InputSummaryEntry 
PlanResultPanel  -->  UserInputsSummaryModel 
UserInputsSummaryModel "1" *--> "unit 1" TimeUnit 
GsonFactory  -->  UuidAdapter 
CatalogService  -->  ValidationException
```