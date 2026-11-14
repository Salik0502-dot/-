import os 
import discord 
from discord.ext import commands
from dotenv import load_dotenv

#把env檔的token讀進來
load_dotenv()
token=os.getenv('DISCORD_BOT_TOKEN')

intents=discord.Intents.default()

#建立機器人，指令是/
intents.message_content = True
bot =commands.Bot(command_prefix="/",intents=intents)

# #指令如果不是'/'的時候要先呼叫總管才有辦法變成/
# @bot.command()
# @commands.has_permissions(administrator= True)
# async def synccommands(ctx):
#     await bot.tree.sync()
#     await ctx.send("同步完成")

@bot.hybrid_command()
async def ping(ctx): 
    '''測試機器人是否在線'''
    await ctx.send("pong")

@bot.hybrid_command()
async def add(ctx, a:int,b:int):
    '''兩數加法''' 
    await ctx.send(a+b)


class PlayView(discord.ui.View):
    def get_content(self,label):
        counter={'剪刀':'石頭','石頭':'布','布':'剪刀'}
        return f'你出了{label}，對手出了{counter[label]},你輸了'

    @discord.ui.button(label='剪刀',style=discord.ButtonStyle.green,emoji="✌🏻")
    #self是PlayView物件本身 interaction 這次按鈕事件
    async def scissors(self,interaction: discord.Interaction,button:discord.ui.Button):
        #await表示他完成後再繼續 
        await interaction.response.edit_message(content=self.get_content(button.label))

    @discord.ui.button(label='石頭',style=discord.ButtonStyle.green,emoji="✊🏻")
    async def rock(self,interaction: discord.Interaction,button:discord.ui.Button):
        await interaction.response.edit_message(content=self.get_content(button.label))

    @discord.ui.button(label='布',style=discord.ButtonStyle.green,emoji="🖐🏻")
    async def peper(self,interaction: discord.Interaction,button:discord.ui.Button):
        await interaction.response.edit_message(content=self.get_content(button.label))

    @discord.ui.button(label='不玩了',style=discord.ButtonStyle.red)
    async def stop(self,interaction: discord.Interaction,button:discord.ui.Button):
        await interaction.response.edit_message(content='你非常沒有風度地停止了遊戲', view=None)



@bot.hybrid_command()
async def play(ctx):
    '''剪刀石頭布'''
    await ctx.send("選擇你要出什麼",view=PlayView())


bot.run(token)
