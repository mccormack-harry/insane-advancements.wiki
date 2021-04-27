<p align="center"><img src="https://github.com/haz8989/insane-advancements/wiki/img/tutorial.png" alt="Tutorial" width="60%"/></p>

```java
public class InsaneExample extends JavaPlugin {
    @Override
    public void onEnable() {
        if (Bukkit.getPluginManager().isPluginEnabled("InsaneAdvancements")) {
            AdvancementManager manager = AdvancementManager.getInstance();
            Tutorial tutorial = new Tutorial(manager);
            manager.registerAdvancementTab(tutorial);
            Bukkit.getPluginManager().registerEvents(tutorial, this);
        }
    }
}
```
```java
public class Tutorial extends RootAdvancement implements Listener {

    private final InsaneAdvancement craftFourSticks;
    private final InsaneAdvancement craftWoodenPickaxe;
    private final InsaneAdvancement collectCobblestone;
    private final InsaneAdvancement craftStonePickaxe;
    private final InsaneAdvancement craftStoneAxe;
    private final InsaneAdvancement collectWood;

    public Tutorial(@NotNull AdvancementManager manager) {
        super(manager, "tutorial", 1,
                new AdvancementDisplay().title("Tutorial").desc("Welcome to the server").icon(Material.GRASS_BLOCK).background(NamespacedKey.minecraft("textures/block/light_blue_concrete.png")));

        craftFourSticks = new InsaneAdvancement(this, "craft_sticks", 4,
                new AdvancementDisplay().title("Is it a Weapon?").desc("Craft 4 sticks").icon(Material.STICK).pos(1, 0));

        craftWoodenPickaxe = new InsaneAdvancement(craftFourSticks, "craft_pickaxe", 1,
                new AdvancementDisplay().title("Tool or Weapon?").desc("Craft a wooden pickaxe").icon(Material.WOODEN_PICKAXE).pos(2, 0));

        collectCobblestone = new InsaneAdvancement(craftWoodenPickaxe, "get_stone", 3,
                new AdvancementDisplay().title("Newbie Miner").desc("Collect 3 cobblestone").icon(Material.COBBLESTONE).pos(3, 0));

        craftStonePickaxe = new InsaneAdvancement(collectCobblestone, "craft_stone_pick", 1,
                new AdvancementDisplay().title("Upgrades").desc("Craft a stone pickaxe").icon(Material.STONE_PICKAXE).pos(4, 0.5f));

        craftStoneAxe = new InsaneAdvancement(collectCobblestone, "craft_stone_axe", 1,
                new AdvancementDisplay().title("Lumberjack").desc("Craft a stone axe").icon(Material.STONE_AXE).pos(4, -0.5f));

        collectWood = new InsaneAdvancement(craftStoneAxe, "collect_wood", 32,
                new AdvancementDisplay().title("Stockpile").desc("Collect 32 logs").icon(Material.OAK_LOG).type(AdvancementType.GOAL).pos(5, -0.5f));
    }

    @EventHandler(ignoreCancelled = true)
    public void onCraftItem(CraftItemEvent event) {
        HumanEntity whoClicked = event.getWhoClicked();
        if (whoClicked instanceof Player) {
            ItemStack result = event.getRecipe().getResult();
            Material type = result.getType();
            if (type == Material.STICK) {
                craftFourSticks.addProgress((Player) whoClicked, result.getAmount());
            } else if (type == Material.WOODEN_PICKAXE) {
                craftWoodenPickaxe.grant((Player) whoClicked);
            } else if (type == Material.STONE_AXE) {
                craftStoneAxe.grant((Player) whoClicked);
            } else if (type == Material.STONE_PICKAXE) {
                craftStonePickaxe.grant((Player) whoClicked);
            }
        }
    }

    @EventHandler(ignoreCancelled = true)
    public void onEntityPickupItem(EntityPickupItemEvent event) {
        LivingEntity player = event.getEntity();
        if (player instanceof Player) {
            Item item = event.getItem();
            if (item.getThrower() == null) {
                Material type = item.getItemStack().getType();
                if (type == Material.COBBLESTONE) {
                    collectCobblestone.addProgress((Player) player, 1);
                }
            }
        }
    }

    @EventHandler(ignoreCancelled = true)
    public void onBlockBreak(BlockBreakEvent event) {
        Material type = event.getBlock().getType();
        if (type.name().endsWith("LOG")) {
            collectWood.addProgress(event.getPlayer(), 1);
        }
    }

    @EventHandler(ignoreCancelled = true)
    public void onAdvancementGrant(AdvancementGrantEvent event) {
        event.getPlayer().sendMessage("Granted: " + event.getAdvancement().getKey());
    }

    @EventHandler(ignoreCancelled = true)
    public void onAdvancementProgress(AdvancementProgressEvent event) {
        Player player = event.getPlayer();
        Advancement advancement = event.getAdvancement();
        player.sendMessage("Progress: " + advancement.getProgress(player) + "/" + advancement.getGoal(player) + " " + advancement.getKey());
    }

    @EventHandler(ignoreCancelled = true)
    public void onAdvancementTabChange(AdvancementTabChangeEvent event) {
        event.getPlayer().sendMessage("New Tab: " + event.getKey());
    }

    @EventHandler(ignoreCancelled = true)
    public void onAdvancementScreenClose(AdvancementScreenCloseEvent event) {
        event.getPlayer().sendMessage("Closed Advancement screen`");
    }

    @EventHandler(ignoreCancelled = true)
    public void onPlayerJoin(PlayerJoinEvent event) {
        this.grant(event.getPlayer());
    }

}
```
