# Assignment-9
def filter_signals(signals, min_strength):

    levels = ["HOLD", "BUY", "STRONG_BUY"]
    output = []

    if min_strength not in levels:
        return output

    min_index = levels.index(min_strength)

    for s in signals:
        if s == "" or "[" not in s:
            continue

        try:
            strength = s[s.find("[")+1 : s.find("]")]
            if strength not in levels:
                continue

            if levels.index(strength) < min_index:
                continue

            parts = s.split("|")
            ticker = parts[0].replace("[" + strength + "]", "").strip()
            note = parts[-1].strip()

            output.append(strength + " (" + ticker + "): " + note)

        except:
            pass

    return output
