Options>vertical split 執行列變上下模式

end""可運用來做為變數印出的後製字元預設是 \n (換行)

[:-1] 最後一個不要 :表示驅動

append 表示附錄

data3 = open("w6_group.txt").read() group = data3.splitlines() result_g = [] registered = [] for line in group: sline = line.split(",")[-1] for m in sline: result_g.append(m) print(result_g)

